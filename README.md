# Elysia (HoHE) Live2D Pack

A fan-made 37-layer RGBA Live2D pack of Elysia (Herrscher of Human: Ego) for [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio). Runs in WebGL2 with no Cubism SDK.

![Elysia (HoHE) preview](preview/workshop_cover.png)

## Open in Studio

[https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=DarRahman/Elysia-HoHe-Live2D-Pack](https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=DarRahman/Elysia-HoHe-Live2D-Pack)

## What's inside

- `elysia-hohe` (`1500x2000`, half-body) with 37 RGBA PNG layers (`schema: 2`).
- Nine expression presets, AIUEO mouth shapes, and metadata in `zh-CN`, `zh-TW`, `en`, `ja`, and `ko`.
- Tuned `faceTurn`, `meshRows: 56` neck deformation, hair and accessory sway, and subtle bust physics.
- Outfit accessories toggle `3/3` in upstream LangCore Studio (`back_cape_drape`, `wing_bell_L`, `wing_bell_R`). `head_fin_R` and `head_fin_R_veil` are also listed under `extraOutfitAccessoryIds` for forks that support `5/5`.

## Motion preview

![Elysia motion demo](preview/hero_demo.gif)

MP4 version: [`preview/preview_demo.mp4`](preview/preview_demo.mp4)

## Previews

Expressions:

![Nine expression presets](preview/expressions_grid.png)

Outfit accessories ON vs OFF:

![Outfit accessories comparison](preview/accessories_compare.png)

AIUEO mouth shapes:

![AIUEO mouth shapes](preview/aiueo_mouth_grid.png)

Head tilts:

![Head tilts](preview/extreme_tilts_compare.png)

## License and disclaimer

The pack layout, layer cleanup, `rig.json` tuning, and metadata by [@DarRahman](https://github.com/DarRahman) are under [`CC-BY-NC-ND-4.0`](LICENSE.md). You can share and load the pack with credit, for non-commercial use only, and without modifying or redistributing altered copies.

This is an unofficial, non-commercial fan project. It is not affiliated with or approved by miHoYo Co., Ltd. / HoYoverse. *Honkai Impact 3rd* and *Elysia (Herrscher of Human: Ego)* belong to miHoYo Co., Ltd. / HoYoverse.

## Credits

Built for [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) (AGPL-3.0) using [langcore-live2d-package-template](https://github.com/Misakago/langcore-live2d-package-template). Thanks to `@marisa1130` for sharing an earlier Elysia build in Discussion #49.

---

### 简体中文简介

这是一个给 **LangCore Live2D Studio** 用的非商业同人 **爱莉希雅（人之律者）** 37 图层半身角色包（`1500x2000`，纯 WebGL2，无需 Cubism SDK），包含 9 种表情、AIUEO 口型和 5 语言元数据。上游 Studio 默认配饰开关为 `3/3`（`back_cape_drape`、`wing_bell_L`、`wing_bell_R`），另附 `extraOutfitAccessoryIds` 字段供支持的分支切换 `5/5`。仅限非商业学习与交流使用（`CC-BY-NC-ND-4.0`），角色版权归 miHoYo / HoYoverse 所有。
