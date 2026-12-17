# מפת הריפו (REPO_MAP)

> קובץ שנוצר אוטומטית. לא עורכים ידנית. מריצים מחדש:
> `python3 .claude/repo-map/repo_map.py`
> הגרסה ל-Claude: [`repo-map.json`](./repo-map.json). הגלובוס האינטראקטיבי: [`repo-map.html`](./repo-map.html) (מורידים ופותחים בדפדפן).

**34 קבצים, 25 קשרים, 0 הפניות שבורות.**

## תרשים

חץ מלא: קישור Markdown. חץ מקווקו: אזכור נתיב בתוך `backticks`. חץ עבה: import בקוד. צבע לפי `status`: ירוק approved, צהוב experimental, כתום draft, אפור deprecated, לבן בלי סטטוס. החצים שיוצאים מ-`INDEX.md` ומ-`README.md` לא מצוירים כי הם מפנים כמעט לכל קובץ. הם מופיעים בטבלאות וב-JSON.

```mermaid
flowchart LR
  n__gitattributes[".gitattributes"]
  n_README_md["README.md"]
  n_bot_py["bot.py"]
  n_requirements_txt["requirements.txt"]
  subgraph n_dir__claude[".claude/"]
    n__claude_settings_json["settings.json"]
  end
  subgraph n_dir_original["original/"]
    n_original__env_example[".env.example"]
    n_original_CONTRIBUTING_md["CONTRIBUTING.md"]
    n_original_LICENSE["LICENSE"]
    n_original_README_md["README.md"]
    n_original_blog_post_md["blog_post.md"]
    n_original_good_first_issues_md["good_first_issues.md"]
    n_original_package_json["package.json"]
    n_original_worker_js["worker.js"]
    n_original_wrangler_toml["wrangler.toml"]
  end
  subgraph n_dir_original_assets["original/assets/"]
    n_original_assets_logo_png["logo.png"]
    n_original_assets_mobile_mockup_png["mobile_mockup.png"]
    n_original_assets_telegram_mockup_png["telegram_mockup.png"]
  end
  subgraph n_dir_upgraded["upgraded/"]
    n_upgraded__env_example[".env.example"]
    n_upgraded_CONTRIBUTING_md["CONTRIBUTING.md"]
    n_upgraded_GUIDE_he_md["GUIDE.he.md"]
    n_upgraded_GUIDE_FOR_ROBY_md["GUIDE_FOR_ROBY.md"]
    n_upgraded_LICENSE["LICENSE"]
    n_upgraded_README_he_md["README.he.md"]
    n_upgraded_README_md["README.md"]
    n_upgraded_blog_post_md["blog_post.md"]
    n_upgraded_good_first_issues_md["good_first_issues.md"]
    n_upgraded_i18n_js["i18n.js"]
    n_upgraded_package_json["package.json"]
    n_upgraded_setup_py["setup.py"]
    n_upgraded_worker_js["worker.js"]
    n_upgraded_wrangler_toml["wrangler.toml"]
  end
  subgraph n_dir_upgraded_assets["upgraded/assets/"]
    n_upgraded_assets_logo_png["logo.png"]
    n_upgraded_assets_mobile_mockup_png["mobile_mockup.png"]
    n_upgraded_assets_telegram_mockup_png["telegram_mockup.png"]
  end
  n_original_CONTRIBUTING_md --> n_original_README_md
  n_original_CONTRIBUTING_md -.-> n_original_worker_js
  n_original_README_md -.-> n_original__env_example
  n_original_README_md -.-> n_original_wrangler_toml
  n_original_blog_post_md -.-> n_original_worker_js
  n_original_good_first_issues_md -.-> n_original_worker_js
  n_upgraded_CONTRIBUTING_md --> n_upgraded_README_md
  n_upgraded_CONTRIBUTING_md -.-> n_upgraded_worker_js
  n_upgraded_GUIDE_he_md -.-> n_upgraded_worker_js
  n_upgraded_GUIDE_FOR_ROBY_md -.-> n_upgraded_setup_py
  n_upgraded_GUIDE_FOR_ROBY_md -.-> n_upgraded_worker_js
  n_upgraded_README_he_md --> n_upgraded_GUIDE_he_md
  n_upgraded_README_he_md --> n_upgraded_GUIDE_FOR_ROBY_md
  n_upgraded_README_he_md -.-> n_upgraded_setup_py
  n_upgraded_README_he_md -.-> n_upgraded_worker_js
  n_upgraded_README_he_md -.-> n_upgraded_wrangler_toml
  n_upgraded_README_md --> n_upgraded_GUIDE_FOR_ROBY_md
  n_upgraded_README_md --> n_upgraded_README_he_md
  n_upgraded_README_md -.-> n_upgraded_setup_py
  n_upgraded_README_md -.-> n_upgraded_worker_js
  n_upgraded_README_md -.-> n_upgraded_wrangler_toml
  n_upgraded_blog_post_md -.-> n_upgraded_worker_js
  n_upgraded_good_first_issues_md -.-> n_upgraded_worker_js
```

## הקבצים המרכזיים

הקבצים שהכי הרבה קבצים אחרים מפנים אליהם.

| קובץ | נכנסים | יוצאים | סטטוס |
|---|---|---|---|
| [`upgraded/worker.js`](./upgraded/worker.js) | 7 | 0 | - |
| [`original/worker.js`](./original/worker.js) | 3 | 0 | - |
| [`upgraded/setup.py`](./upgraded/setup.py) | 3 | 0 | - |
| [`original/README.md`](./original/README.md) | 2 | 2 | - |
| [`upgraded/GUIDE_FOR_ROBY.md`](./upgraded/GUIDE_FOR_ROBY.md) | 2 | 2 | - |
| [`upgraded/README.md`](./upgraded/README.md) | 2 | 5 | - |
| [`upgraded/wrangler.toml`](./upgraded/wrangler.toml) | 2 | 0 | - |
| [`original/.env.example`](./original/.env.example) | 1 | 0 | - |
| [`original/wrangler.toml`](./original/wrangler.toml) | 1 | 0 | - |
| [`upgraded/GUIDE.he.md`](./upgraded/GUIDE.he.md) | 1 | 1 | - |

## כל הקבצים

| קובץ | סוג | סטטוס | נכנסים | יוצאים | כותרת |
|---|---|---|---|---|---|
| [`.claude/settings.json`](./.claude/settings.json) | config | - | 0 | 0 |  |
| [`.gitattributes`](./.gitattributes) | asset | - | 0 | 0 |  |
| [`README.md`](./README.md) | doc | - | 0 | 2 | 🔔 Aura Bell: The Ultimate Smart Doorbell |
| [`bot.py`](./bot.py) | code | - | 0 | 0 |  |
| [`original/.env.example`](./original/.env.example) | asset | - | 1 | 0 |  |
| [`original/CONTRIBUTING.md`](./original/CONTRIBUTING.md) | doc | - | 0 | 2 | 🛎️ Contributing to Dori-Bell: The Over-Engineered Doorbell |
| [`original/LICENSE`](./original/LICENSE) | asset | - | 0 | 0 |  |
| [`original/README.md`](./original/README.md) | doc | - | 2 | 2 | 🛎️ Dori-Bell: The $0 Smart Doorbell |
| [`original/assets/logo.png`](./original/assets/logo.png) | asset | - | 0 | 0 |  |
| [`original/assets/mobile_mockup.png`](./original/assets/mobile_mockup.png) | asset | - | 0 | 0 |  |
| [`original/assets/telegram_mockup.png`](./original/assets/telegram_mockup.png) | asset | - | 0 | 0 |  |
| [`original/blog_post.md`](./original/blog_post.md) | doc | - | 0 | 1 | Introducing Dori-Bell: The $0 Smart Doorbell That's Smart, Useless, and Now a Te |
| [`original/good_first_issues.md`](./original/good_first_issues.md) | doc | - | 0 | 1 | 💡 Good First Issues for Dori-Bell |
| [`original/package.json`](./original/package.json) | config | - | 0 | 0 |  |
| [`original/worker.js`](./original/worker.js) | code | - | 3 | 0 |  |
| [`original/wrangler.toml`](./original/wrangler.toml) | config | - | 1 | 0 |  |
| [`requirements.txt`](./requirements.txt) | asset | - | 0 | 0 |  |
| [`upgraded/.env.example`](./upgraded/.env.example) | asset | - | 0 | 0 |  |
| [`upgraded/CONTRIBUTING.md`](./upgraded/CONTRIBUTING.md) | doc | - | 0 | 2 | 🛎️ Contributing to Dori-Bell: The Over-Engineered Doorbell |
| [`upgraded/GUIDE.he.md`](./upgraded/GUIDE.he.md) | doc | - | 1 | 1 | 📖 מדריך למשתמש - Dori-Bell v2.0 |
| [`upgraded/GUIDE_FOR_ROBY.md`](./upgraded/GUIDE_FOR_ROBY.md) | doc | - | 2 | 2 | 🔔 המדריך של רובי: כך תפעיל את ה-Dori-Bell שלך! |
| [`upgraded/LICENSE`](./upgraded/LICENSE) | asset | - | 0 | 0 |  |
| [`upgraded/README.he.md`](./upgraded/README.he.md) | doc | - | 1 | 5 | 🔔 Aura Bell v2.0: פעמון דלת חכם ומקצועי |
| [`upgraded/README.md`](./upgraded/README.md) | doc | - | 2 | 5 | 🔔 Aura Bell v2.0: The Professional Smart Doorbell |
| [`upgraded/assets/logo.png`](./upgraded/assets/logo.png) | asset | - | 0 | 0 |  |
| [`upgraded/assets/mobile_mockup.png`](./upgraded/assets/mobile_mockup.png) | asset | - | 0 | 0 |  |
| [`upgraded/assets/telegram_mockup.png`](./upgraded/assets/telegram_mockup.png) | asset | - | 0 | 0 |  |
| [`upgraded/blog_post.md`](./upgraded/blog_post.md) | doc | - | 0 | 1 | Introducing Dori-Bell: The $0 Smart Doorbell That's Smart, Useless, and Now a Te |
| [`upgraded/good_first_issues.md`](./upgraded/good_first_issues.md) | doc | - | 0 | 1 | 💡 Good First Issues for Dori-Bell |
| [`upgraded/i18n.js`](./upgraded/i18n.js) | code | - | 0 | 0 |  |
| [`upgraded/package.json`](./upgraded/package.json) | config | - | 0 | 0 |  |
| [`upgraded/setup.py`](./upgraded/setup.py) | code | - | 3 | 0 |  |
| [`upgraded/worker.js`](./upgraded/worker.js) | code | - | 7 | 0 |  |
| [`upgraded/wrangler.toml`](./upgraded/wrangler.toml) | config | - | 2 | 0 |  |

## בריאות הריפו

### הפניות שבורות

אין.

### קבצים ששום קובץ לא מפנה אליהם

- `README.md`
- `bot.py`
- `original/CONTRIBUTING.md`
- `original/blog_post.md`
- `original/good_first_issues.md`
- `upgraded/CONTRIBUTING.md`
- `upgraded/blog_post.md`
- `upgraded/good_first_issues.md`
- `upgraded/i18n.js`
