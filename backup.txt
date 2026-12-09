'use strict';

const fs = require('fs');
const path = require('path');
const crypto = require('crypto');

const fsp = fs.promises;

const MANIFEST_NAME = 'manifest.json';
const LOG_NAME = 'backup.log';
const BACKUP_PREFIX = 'backup_';
const SYNC_DIR_NAME = 'latest';
const DEFAULT_EXCLUDES = ['node_modules', '.git'];
const MTIME_TOLERANCE_MS = 2;

function parseArgs(argv) {
  const [command, ...rest] = argv;
  const positional = [];
  const options = {};

  for (const item of rest) {
    if (item.startsWith('--')) {
      const [key, value = 'true'] = item.slice(2).split('=');
      options[key] = value;
    } else {
      positional.push(item);
    }
  }

  return { command, positional, options };
}

function getTimestamp() {
  return new Date().toISOString().replace('T', '_').replace(/:/g, '-').slice(0, 19);
}

async function log(message, logFile) {
  const line = `[${new Date().toISOString()}] ${message}`;
  console.log(line);
  if (logFile) {
    await fsp.appendFile(logFile, `${line}\n`, 'utf8');
  }
}

async function exists(target) {
  try {
    await fsp.access(target, fs.constants.F_OK);
    return true;
  } catch {
    return false;
  }
}

function hashFile(filePath) {
  return new Promise((resolve, reject) => {
    const hash = crypto.createHash('sha256');
    const stream = fs.createReadStream(filePath);
    stream.on('data', (chunk) => hash.update(chunk));
    stream.on('error', reject);
    stream.on('end', () => resolve(hash.digest('hex')));
  });
}

async function* walk(dir, excludes, skipPath) {
  const entries = await fsp.readdir(dir, { withFileTypes: true });

  for (const entry of entries) {
    const fullPath = path.join(dir, entry.name);
    if (excludes.includes(entry.name) || path.resolve(fullPath) === skipPath) {
      continue;
    }
    if (entry.isDirectory()) {
      yield* walk(fullPath, excludes, skipPath);
    } else if (entry.isFile()) {
      yield fullPath;
    }
  }
}

async function copyPreserving(source, destination, stat) {
  await fsp.mkdir(path.dirname(destination), { recursive: true });
  await fsp.copyFile(source, destination);
  await fsp.utimes(destination, stat.atime, stat.mtime);
}

async function isChanged(sourceStat, destination) {
  try {
    const destStat = await fsp.stat(destination);
    const mtimeDiff = Math.abs(destStat.mtimeMs - sourceStat.mtimeMs);
    return destStat.size !== sourceStat.size || mtimeDiff > MTIME_TOLERANCE_MS;
  } catch {
    return true;
  }
}

async function rotateBackups(destRoot, keep, logFile) {
  const entries = await fsp.readdir(destRoot, { withFileTypes: true });
  const backups = entries
    .filter((e) => e.isDirectory() && e.name.startsWith(BACKUP_PREFIX))
    .map((e) => e.name)
    .sort();

  const toDelete = backups.slice(0, Math.max(0, backups.length - keep));
  for (const name of toDelete) {
    await fsp.rm(path.join(destRoot, name), { recursive: true, force: true });
    await log(`Видалено стару копію: ${name}`, logFile);
  }
}

async function backup(source, destRoot, options) {
  const srcAbs = path.resolve(source);
  const destAbs = path.resolve(destRoot);
  const mode = options.mode || 'full';
  const excludes = DEFAULT_EXCLUDES.concat(options.exclude ? options.exclude.split(',') : []);

  const srcStat = await fsp.stat(srcAbs).catch(() => null);
  if (!srcStat || !srcStat.isDirectory()) {
    throw new Error(`Джерело не існує або не є папкою: ${srcAbs}`);
  }
  if (!['full', 'sync'].includes(mode)) {
    throw new Error(`Невідомий режим: ${mode}. Доступні: full, sync`);
  }

  await fsp.mkdir(destAbs, { recursive: true });
  const logFile = path.join(destAbs, LOG_NAME);
  const targetDir = path.join(
    destAbs,
    mode === 'full' ? `${BACKUP_PREFIX}${getTimestamp()}` : SYNC_DIR_NAME
  );

  await log(`Початок копіювання (${mode}): ${srcAbs} -> ${targetDir}`, logFile);

  const manifest = { created: new Date().toISOString(), source: srcAbs, files: {} };
  let copied = 0;
  let skipped = 0;
  let failed = 0;

  for await (const file of walk(srcAbs, excludes, destAbs)) {
    const relPath = path.relative(srcAbs, file);
    const destFile = path.join(targetDir, relPath);

    try {
      const stat = await fsp.stat(file);
      if (mode === 'sync' && !(await isChanged(stat, destFile))) {
        skipped += 1;
        continue;
      }
      await copyPreserving(file, destFile, stat);
      manifest.files[relPath] = { size: stat.size, sha256: await hashFile(destFile) };
      copied += 1;
    } catch (error) {
      failed += 1;
      await log(`Помилка копіювання ${relPath}: ${error.message}`, logFile);
    }
  }

  if (mode === 'full') {
    await fsp.writeFile(path.join(targetDir, MANIFEST_NAME), JSON.stringify(manifest, null, 2));
    const keep = Number.parseInt(options.keep, 10);
    if (Number.isInteger(keep) && keep > 0) {
      await rotateBackups(destAbs, keep, logFile);
    }
  }

  await log(`Завершено. Скопійовано: ${copied}, пропущено: ${skipped}, помилок: ${failed}`, logFile);
}

async function verify(backupDir) {
  const manifestPath = path.join(backupDir, MANIFEST_NAME);
  if (!(await exists(manifestPath))) {
    throw new Error(`Не знайдено ${MANIFEST_NAME} у ${backupDir}`);
  }

  const manifest = JSON.parse(await fsp.readFile(manifestPath, 'utf8'));
  let ok = true;

  for (const [relPath, info] of Object.entries(manifest.files)) {
    const filePath = path.join(backupDir, relPath);
    if (!(await exists(filePath))) {
      console.log(`ВІДСУТНІЙ: ${relPath}`);
      ok = false;
    } else if ((await hashFile(filePath)) !== info.sha256) {
      console.log(`ПОШКОДЖЕНИЙ: ${relPath}`);
      ok = false;
    }
  }

  console.log(ok ? 'Перевірка пройдена: усі файли цілі.' : 'Перевірка виявила проблеми.');
  return ok;
}

async function restore(backupDir, targetDir) {
  const srcAbs = path.resolve(backupDir);
  const destAbs = path.resolve(targetDir);
  let restored = 0;

  for await (const file of walk(srcAbs, [MANIFEST_NAME], '')) {
    const relPath = path.relative(srcAbs, file);
    const stat = await fsp.stat(file);
    await copyPreserving(file, path.join(destAbs, relPath), stat);
    restored += 1;
  }

  console.log(`Відновлено файлів: ${restored} -> ${destAbs}`);
}

async function main() {
  const { command, positional, options } = parseArgs(process.argv.slice(2));

  switch (command) {
    case 'backup':
      if (positional.length < 2) throw new Error('Потрібно: backup <джерело> <призначення>');
      await backup(positional[0], positional[1], options);
      break;
    case 'verify':
      if (positional.length < 1) throw new Error('Потрібно: verify <папка_копії>');
      process.exitCode = (await verify(positional[0])) ? 0 : 1;
      break;
    case 'restore':
      if (positional.length < 2) throw new Error('Потрібно: restore <папка_копії> <цільова_папка>');
      await restore(positional[0], positional[1]);
      break;
    default:
      console.log(
        'Команди:\n' +
          '  backup <джерело> <призначення> [--mode=full|sync] [--exclude=a,b] [--keep=N]\n' +
          '  verify <папка_копії>\n' +
          '  restore <папка_копії> <цільова_папка>'
      );
  }
}

main().catch((error) => {
  console.error(`Помилка: ${error.message}`);
  process.exitCode = 1;
});
