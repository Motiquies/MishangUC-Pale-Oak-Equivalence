> **已归档 / Archived:** 本仓库已归档，源码与维护已并入 [Motiquies-OpenSource 的 `modules/neoforge-1.21.1/mishanguc-pale-oak-equivalence--main`](https://github.com/Motiquies/Motiquies-OpenSource/tree/main/modules/neoforge-1.21.1/mishanguc-pale-oak-equivalence--main)。历史提交、Release 与下载链接保留；后续修改以公开单仓为准。相关仓库总览见[仓库总览与归档说明](https://github.com/Motiquies/Motiquies-OpenSource/blob/main/docs/LEGACY-REPOSITORIES.md)。  
> This repository is archived. Its source is now maintained in [`modules/neoforge-1.21.1/mishanguc-pale-oak-equivalence--main`](https://github.com/Motiquies/Motiquies-OpenSource/tree/main/modules/neoforge-1.21.1/mishanguc-pale-oak-equivalence--main) of Motiquies-OpenSource. Historical commits and release downloads remain available; see the [repository overview](https://github.com/Motiquies/Motiquies-OpenSource/blob/main/docs/LEGACY-REPOSITORIES.md) for related repositories.

# Mishang UC Pale Oak Equivalence Backport

NeoForge 1.21.1 compatibility source for the Pale Oak behavior required by
the migration pack. Resource preparation and validation are kept as explicit
scripts so the upstream Mishang UC distribution is never embedded here.

Build with Java 21:

```text
gradlew.bat clean build --no-daemon
python validate_resources.py
```

License: LGPL-3.0-or-later.

---

# Mishang UC Pale Oak Equivalence Backport（中文）

面向迁移包所需苍白橡木行为的 NeoForge 1.21.1 兼容源码。资源准备和校验脚本保持独
立，不嵌入上游 Mishang UC 发行物。

Java 21 构建：`gradlew.bat clean build --no-daemon`，再执行 `python validate_resources.py`。

许可证：LGPL-3.0-or-later。
