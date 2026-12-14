# ⚠️ DEPRECATED / DUPLICATE REPOSITORY

> **Status:** This repository is **DEPRECATED** and is a duplicate of [**`aBITnav/img2txt` (Code on Paper)**](https://github.com/aBITnav/img2txt).
> Do not use or deploy from this repository. All active history and code belong in [`aBITnav/img2txt`](https://github.com/aBITnav/img2txt).

## Security Cleanup Summary

This repository previously contained sensitive credentials and unmaintained build/runtime artifacts in source control. The following security remediations have been applied:

1. **Removed exposed GCP service account credentials (`key.json`):** Untracked and deleted `key.json` from the working tree.
2. **Removed hardcoded Django `SECRET_KEY`:** Replaced the hardcoded secret in `img2txt/settings.py` with environment variable lookup (`DJANGO_SECRET_KEY`), and configured `DEBUG` and `ALLOWED_HOSTS` via environment variables (`DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS`).
3. **Removed tracked runtime artifacts:** Removed `db.sqlite3` and compiled Python bytecode (`img2txt/__pycache__/*.pyc`) from git tracking.
4. **Removed vulnerable dependency pins:** Updated `requirements.txt` to remove outdated, vulnerable exact pins (such as `Django==2.1.2` and `urllib3==1.23`).
5. **Added `.gitignore`:** Added rules explicitly ignoring `key.json`, `*.pem`, `.env`, `db.sqlite3`, and `__pycache__/`.

## Required Owner Actions

1. **Revoke/delete the exposed GCP service account key** (`0ba1934f4d4c...`) for `hack-335@scic-8bdc2.iam.gserviceaccount.com` in GCP project `scic-8bdc2` via Google Cloud Console (and rotate any related credentials or rewrite git history if desired before archiving/deleting).
2. **Delete this duplicate `test` repository** once revocation and migration to [`aBITnav/img2txt`](https://github.com/aBITnav/img2txt) are confirmed.

## License

Licensed under the [MIT License](LICENSE).
