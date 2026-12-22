<?php
session_start();

// Yerel deneme için dosya tabanlı kayıt. data/ klasörünü GitHub'a yükleme.
$dataDir = __DIR__ . DIRECTORY_SEPARATOR . 'data';
if (!is_dir($dataDir)) {
    mkdir($dataDir, 0700, true);
}
$usersFile = $dataDir . DIRECTORY_SEPARATOR . 'users.json';
$carsFile = $dataDir . DIRECTORY_SEPARATOR . 'cars.json';
foreach ([$usersFile, $carsFile] as $file) {
    if (!file_exists($file)) file_put_contents($file, '{}', LOCK_EX);
}

function readData(string $file): array {
    $decoded = json_decode((string) @file_get_contents($file), true);
    return is_array($decoded) ? $decoded : [];
}
function writeData(string $file, array $data): void {
    file_put_contents($file, json_encode($data, JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE), LOCK_EX);
}
function h(string $value): string { return htmlspecialchars($value, ENT_QUOTES, 'UTF-8'); }
function charLength(string $value): int { return preg_match_all('/./us', $value, $matches) ?: 0; }

function kullanici_adi_temizle(string $ad): string {
    $ad = strip_tags($ad);
    $ad = preg_replace('/[^\p{L}\p{N}_.\- ]/u', '', $ad) ?? '';
    return trim(preg_replace('/\s+/u', ' ', $ad) ?? '');
}
function passwordChecks(string $password): array {
    return [
        'En az 8 karakter' => charLength($password) >= 8,
        'Büyük harf' => (bool) preg_match('/\p{Lu}/u', $password),
        'Küçük harf' => (bool) preg_match('/\p{Ll}/u', $password),
        'Rakam' => (bool) preg_match('/[0-9]/', $password),
        'Özel karakter' => (bool) preg_match('/[^\p{L}\p{N}\s]/u', $password),
    ];
}
function sifre_puani($s): int {
    return count(array_filter(passwordChecks((string) $s)));
}
function sifre_seviyesi(int $puan): string {
    if ($puan === 5) return 'Güçlü';
    return $puan >= 3 ? 'Orta' : 'Zayıf';
}
function eposta_maskele(string $eposta): string {
    [$ad, $alan] = explode('@', $eposta, 2);
    $son = strlen($ad) > 2 ? substr($ad, -1) : '';
    return substr($ad, 0, 1) . '****' . $son . '@' . $alan;
}

function kullanici_adi_alinmis(array $users, string $ad): bool {
    foreach ($users as $user) {
        if (preg_match('/^' . preg_quote($ad, '/') . '$/iu', $user['username'])) return true;
    }
    return false;
}
// Kabarcık sıralaması: araba dizisini fiyata göre küçükten büyüğe dizer.
function kabarcik_sirala(array $arabalar): array {
    $arabalar = array_values($arabalar);
    $n = count($arabalar);
    for ($i = 0; $i < $n - 1; $i++) {
        $degisti = false;
        for ($j = 0; $j < $n - 1 - $i; $j++) {
            if (($arabalar[$j]['fiyat'] ?? 0) > ($arabalar[$j + 1]['fiyat'] ?? 0)) {
                [$arabalar[$j], $arabalar[$j + 1]] = [$arabalar[$j + 1], $arabalar[$j]];
                $degisti = true;
            }
        }
        if (!$degisti) break;
    }
    return $arabalar;
}

if (empty($_SESSION['csrf'])) $_SESSION['csrf'] = bin2hex(random_bytes(32));
$error = '';
$notice = '';
$username = '';
$email = '';
$checks = null;
$action = $_POST['action'] ?? '';

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    if (!hash_equals($_SESSION['csrf'], (string) ($_POST['csrf'] ?? ''))) {
        $error = 'Oturum doğrulanamadı. Sayfayı yenileyip tekrar deneyin.';
    } elseif ($action === 'register') {
        $username = kullanici_adi_temizle((string) ($_POST['username'] ?? ''));
        $email = strtolower(trim((string) ($_POST['email'] ?? '')));
        $password = (string) ($_POST['password'] ?? '');
        if ($password !== '') $checks = passwordChecks($password);

        if (charLength($username) < 3 || charLength($username) > 24) $error = 'Kullanıcı adı 3–24 karakter olmalı.';
        elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) $error = 'Geçerli bir e-posta adresi girin.';
        elseif (sifre_puani($password) < 5) $error = 'Şifre zayıf. Beş şifre koşulunun tamamını karşılayın.';
        elseif (empty($_POST['terms'])) $error = 'Devam etmek için kullanım koşullarını kabul edin.';
        else {
            $users = readData($usersFile);
            if (kullanici_adi_alinmis($users, $username)) $error = 'Kullanıcı adı alınmış.';
            elseif (isset($users[$email])) $error = 'Bu e-posta ile daha önce kayıt olunmuş.';
            else {
                $users[$email] = ['username' => $username, 'password' => password_hash($password, PASSWORD_DEFAULT)];
                writeData($usersFile, $users);
                session_regenerate_id(true);
                $_SESSION['email'] = $email;
                $_SESSION['username'] = $username;
                header('Location: index.php'); exit;
            }
        }
    } elseif ($action === 'login') {
        $email = strtolower(trim((string) ($_POST['email'] ?? '')));
        $password = (string) ($_POST['password'] ?? '');
        $users = readData($usersFile);
        if (isset($users[$email]) && password_verify($password, $users[$email]['password'])) {
            session_regenerate_id(true);
            $_SESSION['email'] = $email;
            $_SESSION['username'] = $users[$email]['username'];
            header('Location: index.php'); exit;
        }
        $error = 'E-posta veya şifre hatalı.';
    } elseif ($action === 'add_car' && !empty($_SESSION['email'])) {
        $name = trim((string) ($_POST['car_name'] ?? ''));
        $brand = trim((string) ($_POST['brand'] ?? ''));
        $damage = trim((string) ($_POST['damage'] ?? ''));
        $fiyat = filter_var($_POST['fiyat'] ?? '', FILTER_VALIDATE_INT, ['options' => ['min_range' => 1]]);
        if ($name === '' || $brand === '' || $damage === '' || $fiyat === false) $error = 'Araç adı, marka, hasar kaydı ve fiyat (sadece rakam) alanlarını doldurun.';
        else {
            $cars = readData($carsFile);
            $cars[] = ['owner' => $_SESSION['email'], 'name' => $name, 'brand' => $brand, 'damage' => $damage, 'fiyat' => $fiyat];
            writeData($carsFile, $cars);
            header('Location: index.php?added=1'); exit;
        }
    } elseif ($action === 'logout') {
        $_SESSION = [];
        session_destroy();
        header('Location: index.php'); exit;
    }
}
if (isset($_GET['added'])) $notice = 'Araç bilgisi eklendi.';
$loggedIn = !empty($_SESSION['email']);
$mode = $_GET['mode'] ?? 'register';

// Vitrin: arama ve sıralama
$q = trim((string) ($_GET['q'] ?? ''));
$sirala = (string) ($_GET['sirala'] ?? 'artan');
$vitrin = array_values(readData($carsFile));
if ($q !== '') {
    $desen = '/' . preg_quote($q, '/') . '/iu';
    $vitrin = array_values(array_filter($vitrin, fn($car) => preg_match($desen, $car['name'] . ' ' . $car['brand'])));
}
$kabarcik = kabarcik_sirala($vitrin);
$hazir = $vitrin;
usort($hazir, fn($a, $b) => ($a['fiyat'] ?? 0) <=> ($b['fiyat'] ?? 0));
$ayni = $kabarcik === $hazir;

if ($sirala === 'azalan') $vitrin = array_reverse($kabarcik);
elseif ($sirala === 'ad') usort($vitrin, fn($a, $b) => strcasecmp($a['name'], $b['name']));
else $vitrin = $kabarcik;
?>
<!doctype html>
<html lang="tr">
<head>
    <meta charset="utf-8">
    <title>Araç Galerisi</title>
</head>
<body>
<h1>Araç Galerisi</h1>
<?php if ($loggedIn): ?>
    <p>Hoş geldin, <?= h((string) $_SESSION['username']) ?> (<?= h(eposta_maskele($_SESSION['email'])) ?>).</p>
    <form method="post">
        <input type="hidden" name="csrf" value="<?= h($_SESSION['csrf']) ?>">
        <input type="hidden" name="action" value="logout">
        <button type="submit">Çıkış yap</button>
    </form>
    <h2>Araç bilgisi ekle</h2>
    <?php if ($error !== ''): ?><p role="alert"><?= h($error) ?></p><?php endif; ?>
    <?php if ($notice !== ''): ?><p><?= h($notice) ?></p><?php endif; ?>
    <form method="post">
        <input type="hidden" name="csrf" value="<?= h($_SESSION['csrf']) ?>">
        <input type="hidden" name="action" value="add_car">
        <p><label>Araç adı <input name="car_name" required></label></p>
        <p><label>Marka <input name="brand" required></label></p>
        <p><label>Hasar kaydı bilgisi <input name="damage" placeholder="Yok / 12.500 TL" required></label></p>
        <p><label>Fiyat (TL) <input type="number" name="fiyat" min="1" required></label></p>
        <button type="submit">Aracı ekle</button>
    </form>
<?php else: ?>
    <p><a href="?mode=register">Kayıt ol</a> | <a href="?mode=login">Giriş yap</a></p>
    <?php if ($error !== ''): ?><p role="alert"><?= h($error) ?></p><?php endif; ?>
    <?php if ($mode === 'login'): ?>
        <h2>Giriş yap</h2>
        <form method="post">
            <input type="hidden" name="csrf" value="<?= h($_SESSION['csrf']) ?>">
            <input type="hidden" name="action" value="login">
            <p><label>E-posta <input type="email" name="email" required></label></p>
            <p><label>Şifre <input type="password" name="password" required></label></p>
            <button type="submit">Giriş yap</button>
        </form>
    <?php else: ?>
        <h2>Kayıt ol</h2>
        <form method="post" novalidate>
            <input type="hidden" name="csrf" value="<?= h($_SESSION['csrf']) ?>">
            <input type="hidden" name="action" value="register">
            <p><label>Kullanıcı adı <input name="username" value="<?= h($username) ?>" maxlength="24"></label></p>
            <p><label>E-posta <input type="email" name="email" value="<?= h($email) ?>"></label></p>
            <p><label>Şifre <input type="password" name="password"></label></p>
            <p><label><input type="checkbox" name="terms"> Kullanım koşullarını kabul ediyorum.</label></p>
            <button type="submit">Kayıt ol</button>
        </form>
        <?php if ($checks !== null): $puan = count(array_filter($checks)); ?>
            <p>Şifre gücü: <?= h(sifre_seviyesi($puan)) ?> (<?= $puan ?>/5)</p>
            <ul>
            <?php foreach ($checks as $kural => $tamam): ?>
                <li><?= $tamam ? '✓' : '✗' ?> <?= h($kural) ?></li>
            <?php endforeach; ?>
            </ul>
        <?php endif; ?>
    <?php endif; ?>
<?php endif; ?>

<h2>Vitrin</h2>
<form method="get">
    <input name="q" value="<?= h($q) ?>" placeholder="Araç adı veya marka">
    <select name="sirala">
    <?php foreach (['artan' => 'Fiyat: düşükten yükseğe', 'azalan' => 'Fiyat: yüksekten düşüğe', 'ad' => 'Araç adı: A-Z'] as $deger => $yazi): ?>
        <option value="<?= $deger ?>"<?= $sirala === $deger ? ' selected' : '' ?>><?= $yazi ?></option>
    <?php endforeach; ?>
    </select>
    <button type="submit">Ara / Sırala</button>
</form>
<?php if (!$vitrin): ?><p>Araç bulunamadı.</p><?php else: ?>
    <table border="1">
        <tr><th>Araç adı</th><th>Marka</th><th>Hasar kaydı</th><th>Fiyat</th></tr>
        <?php foreach ($vitrin as $car): ?>
        <tr><td><?= h($car['name']) ?></td><td><?= h($car['brand']) ?></td><td><?= h($car['damage']) ?></td>
            <td><?= isset($car['fiyat']) ? number_format($car['fiyat'], 0, ',', '.') . ' TL' : '-' ?></td></tr>
        <?php endforeach; ?>
    </table>
    <p>kabarcik_sirala ile usort sonucu: <?= $ayni ? 'aynı' : 'farklı' ?></p>
<?php endif; ?>
</body>
</html>
