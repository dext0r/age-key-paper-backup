# age-key-paper-backup

Paper backup of an [age](https://github.com/FiloSottile/age) private key for offline cold storage. Prints the secret key (`AGE-SECRET-KEY-1…`) as a QR code and readable text, so you can restore it even if every digital copy is lost.

- Prints on a Bluetooth "cat" thermal printer or on A4 paper.
- Single HTML file that works offline. The page's Content Security Policy blocks all network requests.
- Supports regular, post-quantum and passphrase-encrypted keys.

**Online version:** <https://dext0r.github.io/age-key-paper-backup/>

For real keys, [download the page](https://github.com/dext0r/age-key-paper-backup/raw/main/index.html) and open it offline instead of using the hosted version.

> [!NOTE]
> This project is pure vibe code, written with [Claude](https://claude.ai). Review the code and try it with a throwaway key before trusting it with a real one.

## Usage

1. Open `index.html` in Chrome or Edge.
2. Paste your key or open `key.txt`. The page checks the key's checksum and derives the public key.
3. Click **Print on cat printer** (over Bluetooth), **Download image** (saves a 384 px wide PNG) or **Print on A4**.

On Linux, Bluetooth printing needs `chrome://flags/#enable-experimental-web-platform-features`.

## Encrypted keys

Anyone who sees a printed key can use it. To print a passphrase-protected key instead, encrypt it first and open `key.age` on the page:

```sh
grep AGE-SECRET-KEY key.txt | age -p -a -o key.age
```

Keep the passphrase separately from the printout.

## Restoring from paper

Scan the QR code, save the text as `key.txt` and run:

```sh
age -d -i key.txt -o file file.age
```

## Storage tips

- Scan the QR code right after printing and compare it with the original key.
- Thermal paper fades. For long-term storage, keep a copy on plain paper.
- Store the printout like the key itself: in a safe or another place only you can access.

## Credits

- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase (MIT), bundled in the page
- Printer protocol from [kitty-printer](https://github.com/NaitLee/kitty-printer)
