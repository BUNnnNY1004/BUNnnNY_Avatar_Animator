# BUNnnNY_Avatar_Animator

Installable modules for **BUNnnNY Tool** (Unity). Modules are not part of the base package; they are downloaded inside Unity only when you press **Install**.

| Module | Version | What it does |
|---|---|---|
| Avatar Animator | 1.1.0 (needs BUNnnNY Tool 1.4.2+) | Humanoid pose editing and keys in the AE Timeline: FK keys, Graph Editor, MotionGraph on keys |

## Install (in Unity)
**BUNnnNY/Modules…** (or the Toolbox **Modules** button) → click the module tile. Update and Remove are on the same tile.

## How this repository is used
- `BUNnnNYModules.json` (this branch) is the module list Unity reads.
- Each module version is a release (tag `<id>-v<version>`) with the `.unitypackage` attached.

## Publishing a new version
1. Raise `version` in the module's `BUNnnNYModule.json`.
2. Unity: **BUNnnNY/Export Module/Avatar Animator...** → writes the `.unitypackage` and `BUNnnNYModules.json`.
3. Create release `avatar-animator-v<version>` here and attach the `.unitypackage`.
4. Replace `BUNnnNYModules.json` on `main` with the exported one (GitHub caches it for about 5 minutes).

---

Unity에서 **BUNnnNY/Modules…** 메뉴(또는 Toolbox의 **Modules** 버튼)를 눌러 설치·업데이트·삭제합니다.
