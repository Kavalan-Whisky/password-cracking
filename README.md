# 密碼破解速度與熵值實驗室 (password-cracking)

Educational/defensive security demo (zh-Hant UI, single-file, no dependencies).

- Entropy calculator (charset/length) with zxcvbn-style pattern penalties: dictionary words (incl. l33t), sequences/keyboard walks, repeats, dates/years, classic human patterns.
- Crack-time estimates for MD5 / SHA-256 / bcrypt / Argon2id at labelled illustrative single-GPU rates (order of magnitude).
- Passphrase comparison (Diceware 7,776-word model) and a defensive checklist.
- Warns prominently never to type a real password; analysis is local-only, nothing stored or uploaded.

Open `index.html` in a browser. Educational only.
