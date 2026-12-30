# ub-engine

UnicodeBijoy.com-এর টুলগুলোর ইঞ্জিন ফাইল। ব্রাউজার প্রথমবার এখান থেকে নামায়, তারপর নিজের কাছে রেখে দেয়।
Engine files for the tools on UnicodeBijoy.com. The browser downloads them once and keeps them.

| ফোল্ডার | কোন টুল |
|---|---|
| `passport-photo/` | ছবির ব্যাকগ্রাউন্ড রিমুভার (Image Background Remover) |

- `engine.json`: চলতি সংস্করণ আর প্রতিটা ফাইলের মাপ ও SHA-256
- `1/`, `2/` …: সংস্করণের ফোল্ডার। প্রকাশের পর এর ভেতরের ফাইল বদলানো বা মোছা যাবে না, পুরোনো অ্যাপ এগুলোই চায়
- `licenses/`: ফাইলগুলোর লাইসেন্স (ONNX Runtime ও YuNet: MIT, MODNet: Apache-2.0)
