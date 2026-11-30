## [Unreleased]

### Added

- USD-to-HTML export is now self-contained — the GLB conversion pipeline, viewer template, and VTK-to-USD converter have been vendored into `ansys.tools.visualization_interface.backends.usd`. HTML export no longer requires `ansys-tools-usdviewer`.

### Changed

- Split the `[usd]` optional extra: `[usd]` now installs only `usd-core` and `pygltflib` (the minimum needed for HTML export). The live Qt USD viewer moved to a new `[usd-live-viewer]` extra that pulls in `ansys-tools-usdviewer`.
## [0.13.3](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.13.3) - May 22, 2026


### Added

- Feat: lazy loading pyvista and vtk [#530](https://github.com/ansys/ansys-tools-visualization-interface/pull/530)


### Fixed

- Fix: typo in typehint + additional errors [#532](https://github.com/ansys/ansys-tools-visualization-interface/pull/532)

## [0.13.1](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.13.1) - May 05, 2026


### Fixed

- Fix: Add optional USD dependency [#517](https://github.com/ansys/ansys-tools-visualization-interface/pull/517)

## [0.13.0](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.13.0) - May 04, 2026


### Added

- Feat: python 3.14 support [#480](https://github.com/ansys/ansys-tools-visualization-interface/pull/480)
- Feat: Add USD viewer integration [#486](https://github.com/ansys/ansys-tools-visualization-interface/pull/486)
- Feat: Add name filtering for Plotly [#490](https://github.com/ansys/ansys-tools-visualization-interface/pull/490)


### Dependencies

- Build(deps): bump ansys/actions from 10.2.5 to 10.2.7 [#488](https://github.com/ansys/ansys-tools-visualization-interface/pull/488)
- Build(deps): bump pyvista/setup-headless-display-action from 4.2 to 4.3 [#492](https://github.com/ansys/ansys-tools-visualization-interface/pull/492)
- Build(deps-dev): bump ansys-fluent-core from 0.37.2 to 0.38.0 in the general-dependencies group [#493](https://github.com/ansys/ansys-tools-visualization-interface/pull/493)
- Build(deps): bump actions/download-artifact from 8.0.0 to 8.0.1 [#495](https://github.com/ansys/ansys-tools-visualization-interface/pull/495)
- Build(deps-dev): bump pytest-cov from 7.0.0 to 7.1.0 in the test-dependencies group [#498](https://github.com/ansys/ansys-tools-visualization-interface/pull/498)
- Build(deps): bump actions/cache from 5.0.3 to 5.0.4 [#499](https://github.com/ansys/ansys-tools-visualization-interface/pull/499)
- Build(deps): bump the general-dependencies group across 1 directory with 3 updates [#501](https://github.com/ansys/ansys-tools-visualization-interface/pull/501)
- Build(deps): bump pypa/gh-action-pypi-publish from 1.13.0 to 1.14.0 [#503](https://github.com/ansys/ansys-tools-visualization-interface/pull/503)
- Build(deps): bump codecov/codecov-action from 5.5.2 to 6.0.0 [#504](https://github.com/ansys/ansys-tools-visualization-interface/pull/504)
- Build(deps): bump ansys/actions from 10.2.7 to 10.2.12 [#505](https://github.com/ansys/ansys-tools-visualization-interface/pull/505)
- Build(deps-dev): bump pytest from 9.0.2 to 9.0.3 in the test-dependencies group [#507](https://github.com/ansys/ansys-tools-visualization-interface/pull/507)
- Build(deps): bump actions/cache from 5.0.4 to 5.0.5 [#510](https://github.com/ansys/ansys-tools-visualization-interface/pull/510)
- Build(deps): update trame-vtk requirement from !=2.8.16,<2.11.7,>=2.8.7 to >=2.8.7,!=2.8.16,<2.11.8 in the general-dependencies group [#511](https://github.com/ansys/ansys-tools-visualization-interface/pull/511)
- Build(deps): bump actions/upload-artifact from 7.0.0 to 7.0.1 [#512](https://github.com/ansys/ansys-tools-visualization-interface/pull/512)
- Build(deps-dev): bump pytest-pyvista from 0.3.2 to 0.3.3 in the test-dependencies group across 1 directory [#513](https://github.com/ansys/ansys-tools-visualization-interface/pull/513)
- Build(deps): bump pyvista from 0.47.1 to 0.47.3 in the pyvista group across 1 directory [#514](https://github.com/ansys/ansys-tools-visualization-interface/pull/514)


### Miscellaneous

- Doc: Add extended migration guide [#363](https://github.com/ansys/ansys-tools-visualization-interface/pull/363)
- Build(deps): bump pytest-pyvista from 0.2.0 to 0.3.0 in the test-dependencies group [#370](https://github.com/ansys/ansys-tools-visualization-interface/pull/370)
- Chore: update CHANGELOG for v0.12.0 [#374](https://github.com/ansys/ansys-tools-visualization-interface/pull/374)
- [pre-commit.ci] pre-commit autoupdate [#376](https://github.com/ansys/ansys-tools-visualization-interface/pull/376), [#391](https://github.com/ansys/ansys-tools-visualization-interface/pull/391), [#479](https://github.com/ansys/ansys-tools-visualization-interface/pull/479), [#482](https://github.com/ansys/ansys-tools-visualization-interface/pull/482), [#485](https://github.com/ansys/ansys-tools-visualization-interface/pull/485)
- Chore: update CHANGELOG for v0.12.1 [#377](https://github.com/ansys/ansys-tools-visualization-interface/pull/377)
- Build(deps): bump pyside6 from 6.9.3 to 6.10.0 in the general-dependencies group [#389](https://github.com/ansys/ansys-tools-visualization-interface/pull/389)
- Build(deps): bump ansys-sphinx-theme[autoapi] from 1.6.1 to 1.6.3 in the doc-dependencies group [#390](https://github.com/ansys/ansys-tools-visualization-interface/pull/390)
- Feat(Plotly): Add view buttons, toggle bounding box axes and change between orthogonal and perspective projections [#392](https://github.com/ansys/ansys-tools-visualization-interface/pull/392)
- Feat(plotly): Add night mode button [#394](https://github.com/ansys/ansys-tools-visualization-interface/pull/394)
- Docs: Add support for plotly example rendering [#395](https://github.com/ansys/ansys-tools-visualization-interface/pull/395)
- Build(deps): bump jupytext from 1.17.3 to 1.18.1 in the general-dependencies group [#397](https://github.com/ansys/ansys-tools-visualization-interface/pull/397)
- Fix: Button positioning when resizing [#398](https://github.com/ansys/ansys-tools-visualization-interface/pull/398)
- Chore: update CHANGELOG for v1.0.0a1 [#478](https://github.com/ansys/ansys-tools-visualization-interface/pull/478)
- Build(deps): bump pyvista from 0.47.0 to 0.47.1 in the pyvista group [#483](https://github.com/ansys/ansys-tools-visualization-interface/pull/483)
- Build(deps-dev): bump ansys-sphinx-theme[autoapi] from 1.7.0 to 1.7.2 in the doc-dependencies group [#487](https://github.com/ansys/ansys-tools-visualization-interface/pull/487)


### Maintenance

- Feat: Add Plotly as backend [#378](https://github.com/ansys/ansys-tools-visualization-interface/pull/378)
- Build(deps): bump actions/download-artifact from 7.0.0 to 8.0.0 [#484](https://github.com/ansys/ansys-tools-visualization-interface/pull/484)
- Build(deps): bump actions/upload-artifact from 6.0.0 to 7.0.0 [#489](https://github.com/ansys/ansys-tools-visualization-interface/pull/489)
- [pre-commit.ci] pre-commit autoupdate [#491](https://github.com/ansys/ansys-tools-visualization-interface/pull/491), [#494](https://github.com/ansys/ansys-tools-visualization-interface/pull/494), [#497](https://github.com/ansys/ansys-tools-visualization-interface/pull/497), [#502](https://github.com/ansys/ansys-tools-visualization-interface/pull/502), [#506](https://github.com/ansys/ansys-tools-visualization-interface/pull/506), [#509](https://github.com/ansys/ansys-tools-visualization-interface/pull/509), [#515](https://github.com/ansys/ansys-tools-visualization-interface/pull/515)
- Chore: Update license metadata in pyproject.toml [#508](https://github.com/ansys/ansys-tools-visualization-interface/pull/508)

## [1.0.0a1](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v1.0.0a1) - February 19, 2026


### Miscellaneous

- Chore: update CHANGELOG for v1.0.0a0 [#400](https://github.com/ansys/ansys-tools-visualization-interface/pull/400)
- [pre-commit.ci] pre-commit autoupdate [#401](https://github.com/ansys/ansys-tools-visualization-interface/pull/401), [#412](https://github.com/ansys/ansys-tools-visualization-interface/pull/412), [#415](https://github.com/ansys/ansys-tools-visualization-interface/pull/415), [#417](https://github.com/ansys/ansys-tools-visualization-interface/pull/417), [#418](https://github.com/ansys/ansys-tools-visualization-interface/pull/418), [#423](https://github.com/ansys/ansys-tools-visualization-interface/pull/423), [#426](https://github.com/ansys/ansys-tools-visualization-interface/pull/426), [#431](https://github.com/ansys/ansys-tools-visualization-interface/pull/431), [#443](https://github.com/ansys/ansys-tools-visualization-interface/pull/443), [#444](https://github.com/ansys/ansys-tools-visualization-interface/pull/444), [#451](https://github.com/ansys/ansys-tools-visualization-interface/pull/451), [#453](https://github.com/ansys/ansys-tools-visualization-interface/pull/453), [#467](https://github.com/ansys/ansys-tools-visualization-interface/pull/467), [#473](https://github.com/ansys/ansys-tools-visualization-interface/pull/473)
- Docs: Update README.txt [#403](https://github.com/ansys/ansys-tools-visualization-interface/pull/403)
- Doc: Update backends in readme [#404](https://github.com/ansys/ansys-tools-visualization-interface/pull/404)
- Feat: Add optional tree structure to MeshObjectPlot class [#405](https://github.com/ansys/ansys-tools-visualization-interface/pull/405)
- Fix: Example doc reference [#406](https://github.com/ansys/ansys-tools-visualization-interface/pull/406)
- Feat(plotly): Link names to hover info [#407](https://github.com/ansys/ansys-tools-visualization-interface/pull/407)
- Feat(plotly): Add plotly dash as backend [#411](https://github.com/ansys/ansys-tools-visualization-interface/pull/411)
- Build(deps): bump pyvista from 0.46.3 to 0.46.4 in the pyvista group [#414](https://github.com/ansys/ansys-tools-visualization-interface/pull/414)
- Build(deps-dev): bump pytest from 8.4.2 to 9.0.0 in the test-dependencies group [#416](https://github.com/ansys/ansys-tools-visualization-interface/pull/416)
- Feat: Add VTKHDF files management [#419](https://github.com/ansys/ansys-tools-visualization-interface/pull/419)
- Build(deps-dev): bump pyside6 from 6.10.0 to 6.10.1 in the general-dependencies group [#420](https://github.com/ansys/ansys-tools-visualization-interface/pull/420)
- Build(deps-dev): bump pytest from 9.0.0 to 9.0.1 in the test-dependencies group [#421](https://github.com/ansys/ansys-tools-visualization-interface/pull/421)
- Build(deps-dev): bump ansys-fluent-core from 0.35.0 to 0.37.0 in the general-dependencies group [#424](https://github.com/ansys/ansys-tools-visualization-interface/pull/424)
- Chore: Update missing or outdated files [#425](https://github.com/ansys/ansys-tools-visualization-interface/pull/425)
- Build(deps-dev): bump the test-dependencies group with 2 updates [#429](https://github.com/ansys/ansys-tools-visualization-interface/pull/429)
- Build(deps-dev): bump the doc-dependencies group with 2 updates [#430](https://github.com/ansys/ansys-tools-visualization-interface/pull/430)
- Fix: potential bug related to widgets in \`PyVistaBackendInterface\` class [#433](https://github.com/ansys/ansys-tools-visualization-interface/pull/433)
- Docs: Update \`\`CONTRIBUTORS.md\`\` with the latest contributors [#434](https://github.com/ansys/ansys-tools-visualization-interface/pull/434)
- Build(deps-dev): bump ansys-sphinx-theme[autoapi] from 1.6.3 to 1.6.4 in the doc-dependencies group [#438](https://github.com/ansys/ansys-tools-visualization-interface/pull/438)
- Build(deps-dev): bump ansys-fluent-core from 0.37.0 to 0.37.1 in the general-dependencies group [#445](https://github.com/ansys/ansys-tools-visualization-interface/pull/445)
- Fix: logic for converting pyvista volumetric meshes to plotly mesh3d [#446](https://github.com/ansys/ansys-tools-visualization-interface/pull/446)
- Test: add plotly tests for volumetric meshes [#449](https://github.com/ansys/ansys-tools-visualization-interface/pull/449)
- Feat: process and plot contour over a mesh during pv to mesh3d conversion [#450](https://github.com/ansys/ansys-tools-visualization-interface/pull/450)
- Build(deps): bump pyvista from 0.46.4 to 0.46.5 in the pyvista group [#458](https://github.com/ansys/ansys-tools-visualization-interface/pull/458)
- Build(deps): bump the general-dependencies group across 1 directory with 2 updates [#459](https://github.com/ansys/ansys-tools-visualization-interface/pull/459)
- Build(deps-dev): bump jupytext from 1.19.0 to 1.19.1 in the general-dependencies group [#460](https://github.com/ansys/ansys-tools-visualization-interface/pull/460)
- Fix: Except pass issue [#463](https://github.com/ansys/ansys-tools-visualization-interface/pull/463)
- Feat: Add parallel projection button [#464](https://github.com/ansys/ansys-tools-visualization-interface/pull/464)
- Feat: more customization APIs [#466](https://github.com/ansys/ansys-tools-visualization-interface/pull/466)
- Build(deps-dev): bump the general-dependencies group with 2 updates [#469](https://github.com/ansys/ansys-tools-visualization-interface/pull/469)
- Build(deps-dev): bump ansys-sphinx-theme[autoapi] from 1.6.4 to 1.7.0 in the doc-dependencies group [#470](https://github.com/ansys/ansys-tools-visualization-interface/pull/470)
- Fix: limit \`trame-vtk\` version [#471](https://github.com/ansys/ansys-tools-visualization-interface/pull/471)
- Fix: labels visibility issue [#474](https://github.com/ansys/ansys-tools-visualization-interface/pull/474)
- Build(deps): bump the general-dependencies group with 2 updates [#475](https://github.com/ansys/ansys-tools-visualization-interface/pull/475)
- Build(deps): bump pyvista from 0.46.5 to 0.47.0 in the pyvista group [#476](https://github.com/ansys/ansys-tools-visualization-interface/pull/476)


### Maintenance

- Build(deps): bump actions/download-artifact from 5.0.0 to 6.0.0 [#408](https://github.com/ansys/ansys-tools-visualization-interface/pull/408)
- Build(deps): bump ansys/actions from 10.1.4 to 10.1.5 [#413](https://github.com/ansys/ansys-tools-visualization-interface/pull/413)
- Build(deps): bump actions/checkout from 5.0.0 to 6.0.0 [#422](https://github.com/ansys/ansys-tools-visualization-interface/pull/422)
- Build(deps): bump ansys/actions from 10.1.5 to 10.2.2 [#427](https://github.com/ansys/ansys-tools-visualization-interface/pull/427)
- Build(deps): bump actions/checkout from 6.0.0 to 6.0.1 [#428](https://github.com/ansys/ansys-tools-visualization-interface/pull/428)
- Build(deps): bump actions/cache from 4.3.0 to 5.0.1 [#435](https://github.com/ansys/ansys-tools-visualization-interface/pull/435)
- Build(deps): bump ansys/actions from 10.2.2 to 10.2.3 [#437](https://github.com/ansys/ansys-tools-visualization-interface/pull/437)
- Build(deps): bump actions/download-artifact from 6.0.0 to 7.0.0 [#439](https://github.com/ansys/ansys-tools-visualization-interface/pull/439)
- Build(deps): bump codecov/codecov-action from 5.5.1 to 5.5.2 [#440](https://github.com/ansys/ansys-tools-visualization-interface/pull/440)
- Build(deps): bump actions/upload-artifact from 4.6.2 to 6.0.0 [#441](https://github.com/ansys/ansys-tools-visualization-interface/pull/441)
- Feat: Tree show/hide [#455](https://github.com/ansys/ansys-tools-visualization-interface/pull/455)
- Build(deps): bump actions/cache from 5.0.1 to 5.0.2 [#456](https://github.com/ansys/ansys-tools-visualization-interface/pull/456)
- Build(deps): bump actions/checkout from 6.0.1 to 6.0.2 [#457](https://github.com/ansys/ansys-tools-visualization-interface/pull/457)
- Build(deps): bump ansys/actions from 10.2.3 to 10.2.4 [#461](https://github.com/ansys/ansys-tools-visualization-interface/pull/461)
- Feat: Add PyVista animations [#462](https://github.com/ansys/ansys-tools-visualization-interface/pull/462)
- Feat: Add customization APIs [#465](https://github.com/ansys/ansys-tools-visualization-interface/pull/465)
- Build(deps): bump actions/cache from 5.0.2 to 5.0.3 [#468](https://github.com/ansys/ansys-tools-visualization-interface/pull/468)
- Build(deps): bump ansys/actions from 10.2.4 to 10.2.5 [#477](https://github.com/ansys/ansys-tools-visualization-interface/pull/477)

## [1.0.0a0](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v1.0.0a0) - October 20, 2025


### Miscellaneous

- Doc: Add extended migration guide [#363](https://github.com/ansys/ansys-tools-visualization-interface/pull/363)
- Build(deps): bump pytest-pyvista from 0.2.0 to 0.3.0 in the test-dependencies group [#370](https://github.com/ansys/ansys-tools-visualization-interface/pull/370)
- Chore: update CHANGELOG for v0.12.0 [#374](https://github.com/ansys/ansys-tools-visualization-interface/pull/374)
- [pre-commit.ci] pre-commit autoupdate [#376](https://github.com/ansys/ansys-tools-visualization-interface/pull/376), [#391](https://github.com/ansys/ansys-tools-visualization-interface/pull/391)
- Chore: update CHANGELOG for v0.12.1 [#377](https://github.com/ansys/ansys-tools-visualization-interface/pull/377)
- Build(deps): bump pyside6 from 6.9.3 to 6.10.0 in the general-dependencies group [#389](https://github.com/ansys/ansys-tools-visualization-interface/pull/389)
- Build(deps): bump ansys-sphinx-theme[autoapi] from 1.6.1 to 1.6.3 in the doc-dependencies group [#390](https://github.com/ansys/ansys-tools-visualization-interface/pull/390)
- Feat(Plotly): Add view buttons, toggle bounding box axes and change between orthogonal and perspective projections [#392](https://github.com/ansys/ansys-tools-visualization-interface/pull/392)
- Feat(plotly): Add night mode button [#394](https://github.com/ansys/ansys-tools-visualization-interface/pull/394)
- Docs: Add support for plotly example rendering [#395](https://github.com/ansys/ansys-tools-visualization-interface/pull/395)
- Build(deps): bump jupytext from 1.17.3 to 1.18.1 in the general-dependencies group [#397](https://github.com/ansys/ansys-tools-visualization-interface/pull/397)
- Fix: Button positioning when resizing [#398](https://github.com/ansys/ansys-tools-visualization-interface/pull/398)


### Maintenance

- Feat: Add Plotly as backend [#378](https://github.com/ansys/ansys-tools-visualization-interface/pull/378)

## [0.12.1](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.12.1) - October 07, 2025


### Miscellaneous

- Fix: Uninitialized variable in PyVistaBackendInterface [#375](https://github.com/ansys/ansys-tools-visualization-interface/pull/375)

## [0.12.0](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.12.0) - October 06, 2025


### Added

- Feat: Refactor picker to allow custom callbacks [#360](https://github.com/ansys/ansys-tools-visualization-interface/pull/360)


### Miscellaneous

- Chore: update changelog for v0.11.0 [#318](https://github.com/ansys/ansys-tools-visualization-interface/pull/318)
- Build(deps): bump ansys-sphinx-theme from 1.5.2 to 1.5.3 in the doc-dependencies group [#321](https://github.com/ansys/ansys-tools-visualization-interface/pull/321)
- [pre-commit.ci] pre-commit autoupdate [#322](https://github.com/ansys/ansys-tools-visualization-interface/pull/322), [#324](https://github.com/ansys/ansys-tools-visualization-interface/pull/324), [#326](https://github.com/ansys/ansys-tools-visualization-interface/pull/326), [#328](https://github.com/ansys/ansys-tools-visualization-interface/pull/328), [#329](https://github.com/ansys/ansys-tools-visualization-interface/pull/329), [#333](https://github.com/ansys/ansys-tools-visualization-interface/pull/333), [#353](https://github.com/ansys/ansys-tools-visualization-interface/pull/353), [#361](https://github.com/ansys/ansys-tools-visualization-interface/pull/361)
- Build(deps): bump pytest-pyvista from 0.1.9 to 0.2.0 in the test-dependencies group [#323](https://github.com/ansys/ansys-tools-visualization-interface/pull/323)
- Build(deps): bump pyvista from 0.45.2 to 0.45.3 in the pyvista group [#325](https://github.com/ansys/ansys-tools-visualization-interface/pull/325)
- Build(deps): bump ansys-fluent-core from 0.33.0 to 0.34.0 in the general-dependencies group [#327](https://github.com/ansys/ansys-tools-visualization-interface/pull/327)
- Build(deps): bump pyvista from 0.45.3 to 0.46.0 in the pyvista group [#330](https://github.com/ansys/ansys-tools-visualization-interface/pull/330)
- Build(deps): bump ansys-fluent-core from 0.34.0 to 0.34.1 in the general-dependencies group [#331](https://github.com/ansys/ansys-tools-visualization-interface/pull/331)
- Build(deps): bump actions/download-artifact from 4.3.0 to 5.0.0 [#332](https://github.com/ansys/ansys-tools-visualization-interface/pull/332)
- Build(deps): bump actions/checkout from 4 to 5 [#334](https://github.com/ansys/ansys-tools-visualization-interface/pull/334)
- Build(deps): bump ansys-fluent-core from 0.34.1 to 0.34.2 in the general-dependencies group [#335](https://github.com/ansys/ansys-tools-visualization-interface/pull/335)
- Build(deps): bump pyvista from 0.46.0 to 0.46.1 in the pyvista group [#336](https://github.com/ansys/ansys-tools-visualization-interface/pull/336)
- Test: Add interaction testing [#352](https://github.com/ansys/ansys-tools-visualization-interface/pull/352)
- Fix: Remove buttons in screenshots [#354](https://github.com/ansys/ansys-tools-visualization-interface/pull/354)
- Fix: Add measure tool dark mode [#355](https://github.com/ansys/ansys-tools-visualization-interface/pull/355)
- Feat: Add rotation center selection [#357](https://github.com/ansys/ansys-tools-visualization-interface/pull/357)
- Fix: Avoid importing VTK on startup [#358](https://github.com/ansys/ansys-tools-visualization-interface/pull/358)
- Fix: Mesh slider unclick makes buttons disappear [#362](https://github.com/ansys/ansys-tools-visualization-interface/pull/362)
- Fix: Custom picker init arguments [#365](https://github.com/ansys/ansys-tools-visualization-interface/pull/365)
- Fix: Zizmor fixes [#366](https://github.com/ansys/ansys-tools-visualization-interface/pull/366)
- Fix: Improve button quality [#367](https://github.com/ansys/ansys-tools-visualization-interface/pull/367)
- Feat: Add buttons to Trame viewer [#368](https://github.com/ansys/ansys-tools-visualization-interface/pull/368)
- Maint: Zizmor ignore cache issue [#369](https://github.com/ansys/ansys-tools-visualization-interface/pull/369)
- Build(deps): bump pyside6 from 6.9.2 to 6.9.3 in the general-dependencies group [#371](https://github.com/ansys/ansys-tools-visualization-interface/pull/371)


### Maintenance

- Feat: Add night mode and reorganize buttons [#359](https://github.com/ansys/ansys-tools-visualization-interface/pull/359)
- Build(deps): bump ansys/actions from 10.1.3 to 10.1.4 [#372](https://github.com/ansys/ansys-tools-visualization-interface/pull/372)
- Build(deps): bump peter-evans/create-or-update-comment from 4.0.0 to 5.0.0 [#373](https://github.com/ansys/ansys-tools-visualization-interface/pull/373)

## [0.11.0](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.11.0) - July 01, 2025


### Miscellaneous

- Chore: update changelog for v0.10.0 [#307](https://github.com/ansys/ansys-tools-visualization-interface/pull/307)
- Build(deps): bump ansys-fluent-core from 0.32.1 to 0.32.2 in the general-dependencies group [#308](https://github.com/ansys/ansys-tools-visualization-interface/pull/308)
- Build(deps): bump pytest from 8.4.0 to 8.4.1 in the test-dependencies group [#309](https://github.com/ansys/ansys-tools-visualization-interface/pull/309)
- [pre-commit.ci] pre-commit autoupdate [#310](https://github.com/ansys/ansys-tools-visualization-interface/pull/310), [#317](https://github.com/ansys/ansys-tools-visualization-interface/pull/317)
- Fix: improve kwargs processing in `show` [#312](https://github.com/ansys/ansys-tools-visualization-interface/pull/312)
- Build(deps): bump ansys-fluent-core from 0.32.2 to 0.33.0 in the general-dependencies group [#314](https://github.com/ansys/ansys-tools-visualization-interface/pull/314)
- Build(deps): bump the doc-dependencies group across 1 directory with 3 updates [#315](https://github.com/ansys/ansys-tools-visualization-interface/pull/315)
- Maint: add security.md file [#316](https://github.com/ansys/ansys-tools-visualization-interface/pull/316)

## [0.10.0](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.10.0) - June 19, 2025


### Dependencies

- build(deps): bump actions/download-artifact from 4.1.9 to 4.2.1 [#280](https://github.com/ansys/ansys-tools-visualization-interface/pull/280)
- build(deps): bump the general-dependencies group with 2 updates [#284](https://github.com/ansys/ansys-tools-visualization-interface/pull/284), [#297](https://github.com/ansys/ansys-tools-visualization-interface/pull/297)
- build(deps): bump pyvista/setup-headless-display-action from 3 to 4 [#285](https://github.com/ansys/ansys-tools-visualization-interface/pull/285)
- build(deps): bump actions/download-artifact from 4.2.1 to 4.3.0 [#286](https://github.com/ansys/ansys-tools-visualization-interface/pull/286)
- build(deps): bump ansys-fluent-core from 0.30.4 to 0.30.5 in the general-dependencies group [#289](https://github.com/ansys/ansys-tools-visualization-interface/pull/289)
- build(deps): bump pyvista from 0.45.0 to 0.45.1 in the pyvista group [#292](https://github.com/ansys/ansys-tools-visualization-interface/pull/292)
- build(deps): bump pyvista from 0.45.1 to 0.45.2 in the pyvista group [#294](https://github.com/ansys/ansys-tools-visualization-interface/pull/294)


### Miscellaneous

- Build(deps): bump pyside6 from 6.9.0 to 6.9.1 in the general-dependencies group [#301](https://github.com/ansys/ansys-tools-visualization-interface/pull/301)
- Build(deps): bump pytest from 8.3.5 to 8.4.0 in the test-dependencies group [#302](https://github.com/ansys/ansys-tools-visualization-interface/pull/302)
- Build(deps): bump ansys/actions from 9 to 10 [#303](https://github.com/ansys/ansys-tools-visualization-interface/pull/303)
- [pre-commit.ci] pre-commit autoupdate [#304](https://github.com/ansys/ansys-tools-visualization-interface/pull/304)
- Build(deps): bump pytest-cov from 6.1.1 to 6.2.1 in the test-dependencies group [#305](https://github.com/ansys/ansys-tools-visualization-interface/pull/305)
- Feat: improve optional arguments in `show` [#306](https://github.com/ansys/ansys-tools-visualization-interface/pull/306)


### Documentation

- maint: Update PyVista [#288](https://github.com/ansys/ansys-tools-visualization-interface/pull/288)


### Maintenance

- chore: update CHANGELOG for v0.9.0 [#278](https://github.com/ansys/ansys-tools-visualization-interface/pull/278)
- maint: Add missing input token to release CI [#279](https://github.com/ansys/ansys-tools-visualization-interface/pull/279)
- chore: update CHANGELOG for v0.9.1 [#282](https://github.com/ansys/ansys-tools-visualization-interface/pull/282)
- [pre-commit.ci] pre-commit autoupdate [#283](https://github.com/ansys/ansys-tools-visualization-interface/pull/283), [#287](https://github.com/ansys/ansys-tools-visualization-interface/pull/287), [#290](https://github.com/ansys/ansys-tools-visualization-interface/pull/290), [#293](https://github.com/ansys/ansys-tools-visualization-interface/pull/293), [#295](https://github.com/ansys/ansys-tools-visualization-interface/pull/295), [#296](https://github.com/ansys/ansys-tools-visualization-interface/pull/296), [#298](https://github.com/ansys/ansys-tools-visualization-interface/pull/298)
- chore: update CHANGELOG for v0.9.2 [#300](https://github.com/ansys/ansys-tools-visualization-interface/pull/300)

## [0.9.2](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.9.2) - June 03, 2025


### Documentation

- docs: avoid parallelization [#299](https://github.com/ansys/ansys-tools-visualization-interface/pull/299)

## [0.9.1](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.9.1) - April 21, 2025


### Fixed

- fix: pyvista read-only behaviour [#281](https://github.com/ansys/ansys-tools-visualization-interface/pull/281)

## [0.9.0](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.9.0) - April 15, 2025


### Fixed

- fix: issues on changelog formats [#233](https://github.com/ansys/ansys-tools-visualization-interface/pull/233)
- fix: Allow jupyter backend manual selection [#275](https://github.com/ansys/ansys-tools-visualization-interface/pull/275)


### Dependencies

- build(deps): bump ansys-fluent-core from 0.28.1 to 0.28.2 in the general-dependencies group [#234](https://github.com/ansys/ansys-tools-visualization-interface/pull/234)
- build(deps): bump ansys-sphinx-theme from 1.2.4 to 1.2.6 in the doc-dependencies group [#235](https://github.com/ansys/ansys-tools-visualization-interface/pull/235)
- build(deps): bump pyside6 from 6.8.1 to 6.8.2 in the general-dependencies group [#238](https://github.com/ansys/ansys-tools-visualization-interface/pull/238)
- build(deps): bump the general-dependencies group with 2 updates [#240](https://github.com/ansys/ansys-tools-visualization-interface/pull/240), [#246](https://github.com/ansys/ansys-tools-visualization-interface/pull/246), [#274](https://github.com/ansys/ansys-tools-visualization-interface/pull/274)
- build(deps): bump the doc-dependencies group across 1 directory with 2 updates [#242](https://github.com/ansys/ansys-tools-visualization-interface/pull/242)
- build(deps): bump sphinx-gallery from 0.18.0 to 0.19.0 in the doc-dependencies group [#247](https://github.com/ansys/ansys-tools-visualization-interface/pull/247)
- build(deps): bump the doc-dependencies group with 3 updates [#253](https://github.com/ansys/ansys-tools-visualization-interface/pull/253)
- build(deps): bump pytest from 8.3.4 to 8.3.5 in the test-dependencies group [#256](https://github.com/ansys/ansys-tools-visualization-interface/pull/256)
- build(deps): bump sphinx from 8.2.1 to 8.2.3 in the doc-dependencies group [#257](https://github.com/ansys/ansys-tools-visualization-interface/pull/257)
- build(deps): bump ansys-fluent-core from 0.29.0 to 0.30.0 in the general-dependencies group [#262](https://github.com/ansys/ansys-tools-visualization-interface/pull/262)
- build(deps): bump ansys-fluent-core from 0.30.0 to 0.30.2 in the general-dependencies group [#264](https://github.com/ansys/ansys-tools-visualization-interface/pull/264)
- build(deps): bump pyside6 from 6.8.2.1 to 6.8.3 in the general-dependencies group [#266](https://github.com/ansys/ansys-tools-visualization-interface/pull/266)
- build(deps): bump pyside6 from 6.8.3 to 6.9.0 in the general-dependencies group [#269](https://github.com/ansys/ansys-tools-visualization-interface/pull/269)
- build(deps): bump pytest-cov from 6.0.0 to 6.1.1 in the test-dependencies group [#270](https://github.com/ansys/ansys-tools-visualization-interface/pull/270)
- build(deps): bump ansys/actions from 8 to 9 [#273](https://github.com/ansys/ansys-tools-visualization-interface/pull/273)


### Maintenance

- chore: update CHANGELOG for v0.8.0 [#230](https://github.com/ansys/ansys-tools-visualization-interface/pull/230)
- chore: update CHANGELOG for v0.8.1 [#232](https://github.com/ansys/ansys-tools-visualization-interface/pull/232)
- [pre-commit.ci] pre-commit autoupdate [#236](https://github.com/ansys/ansys-tools-visualization-interface/pull/236), [#237](https://github.com/ansys/ansys-tools-visualization-interface/pull/237), [#239](https://github.com/ansys/ansys-tools-visualization-interface/pull/239), [#243](https://github.com/ansys/ansys-tools-visualization-interface/pull/243), [#254](https://github.com/ansys/ansys-tools-visualization-interface/pull/254), [#258](https://github.com/ansys/ansys-tools-visualization-interface/pull/258), [#260](https://github.com/ansys/ansys-tools-visualization-interface/pull/260), [#263](https://github.com/ansys/ansys-tools-visualization-interface/pull/263), [#265](https://github.com/ansys/ansys-tools-visualization-interface/pull/265), [#267](https://github.com/ansys/ansys-tools-visualization-interface/pull/267), [#272](https://github.com/ansys/ansys-tools-visualization-interface/pull/272), [#276](https://github.com/ansys/ansys-tools-visualization-interface/pull/276)
- maint: Update dev version [#248](https://github.com/ansys/ansys-tools-visualization-interface/pull/248)
- chore: update CHANGELOG for v0.8.3 [#251](https://github.com/ansys/ansys-tools-visualization-interface/pull/251)
- docs: Update ``CONTRIBUTORS.md`` with the latest contributors [#271](https://github.com/ansys/ansys-tools-visualization-interface/pull/271)


### Test

- test: Add tests for dark mode [#229](https://github.com/ansys/ansys-tools-visualization-interface/pull/229)

## [0.8.3](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.8.3) - 2025-02-21


### Fixed

- fix: Upper limit for flit version [#250](https://github.com/ansys/ansys-tools-visualization-interface/pull/250)

[0.8.2](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.8.2) - 2025-02-21


### Dependencies

- build(deps): bump the general-dependencies group with 2 updates [#246](https://github.com/ansys/ansys-tools-visualization-interface/pull/246)

## [0.8.1](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.8.1) - 2025-01-15


### Fixed

- fix: Revert some bad changes from pre-commit [#231](https://github.com/ansys/ansys-tools-visualization-interface/pull/231)

## [0.8.0](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.8.0) - 2025-01-15


### Added

- feat: Add dark mode when background is dark [#228](https://github.com/ansys/ansys-tools-visualization-interface/pull/228)


### Dependencies

- build(deps): bump ansys-fluent-core from 0.28.0 to 0.28.1 in the general-dependencies group [#226](https://github.com/ansys/ansys-tools-visualization-interface/pull/226)


### Maintenance

- chore: update CHANGELOG for v0.7.0 [#225](https://github.com/ansys/ansys-tools-visualization-interface/pull/225)


### Test

- [pre-commit.ci] pre-commit autoupdate [#227](https://github.com/ansys/ansys-tools-visualization-interface/pull/227)

## [0.7.0](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.7.0) - 2025-01-10


### Added

- fix: PyVista Qt integration in third-party applications [#223](https://github.com/ansys/ansys-tools-visualization-interface/pull/223)


### Fixed

- fix: avoid passing twice same argument [#207](https://github.com/ansys/ansys-tools-visualization-interface/pull/207)
- fix: Changelog links [#212](https://github.com/ansys/ansys-tools-visualization-interface/pull/212)
- fix: Convert old links to markdown format [#213](https://github.com/ansys/ansys-tools-visualization-interface/pull/213)


### Dependencies

- build(deps): bump ansys-fluent-core from 0.26.1 to 0.27.0 in the general-dependencies group [#197](https://github.com/ansys/ansys-tools-visualization-interface/pull/197)
- build(deps): bump pytest from 8.3.3 to 8.3.4 in the test-dependencies group [#198](https://github.com/ansys/ansys-tools-visualization-interface/pull/198)
- build(deps): bump sphinx-autoapi from 3.3.3 to 3.4.0 in the doc-dependencies group [#199](https://github.com/ansys/ansys-tools-visualization-interface/pull/199)
- build(deps): bump pyvista/setup-headless-display-action from 2 to 3 [#200](https://github.com/ansys/ansys-tools-visualization-interface/pull/200)
- build(deps): bump pyside6 from 6.8.0.2 to 6.8.1 in the general-dependencies group [#203](https://github.com/ansys/ansys-tools-visualization-interface/pull/203)
- build(deps): bump ansys-sphinx-theme from 1.2.2 to 1.2.3 in the doc-dependencies group [#204](https://github.com/ansys/ansys-tools-visualization-interface/pull/204)
- build(deps): bump jupytext from 1.16.4 to 1.16.5 in the general-dependencies group [#214](https://github.com/ansys/ansys-tools-visualization-interface/pull/214)
- build(deps): bump the doc-dependencies group across 1 directory with 2 updates [#219](https://github.com/ansys/ansys-tools-visualization-interface/pull/219)
- build(deps): bump the general-dependencies group across 1 directory with 2 updates [#222](https://github.com/ansys/ansys-tools-visualization-interface/pull/222)


### Maintenance

- chore: update CHANGELOG for v0.6.0 [#196](https://github.com/ansys/ansys-tools-visualization-interface/pull/196)
- [pre-commit.ci] pre-commit autoupdate [#201](https://github.com/ansys/ansys-tools-visualization-interface/pull/201), [#205](https://github.com/ansys/ansys-tools-visualization-interface/pull/205), [#215](https://github.com/ansys/ansys-tools-visualization-interface/pull/215), [#218](https://github.com/ansys/ansys-tools-visualization-interface/pull/218)
- chore: update CHANGELOG for v0.6.1 [#210](https://github.com/ansys/ansys-tools-visualization-interface/pull/210)
- chore: update CHANGELOG for v0.6.2 [#211](https://github.com/ansys/ansys-tools-visualization-interface/pull/211)


### Test

- [pre-commit.ci] pre-commit autoupdate [#221](https://github.com/ansys/ansys-tools-visualization-interface/pull/221)

## [0.6.2](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.6.2) - 2024-12-12


### Fixed

- fix: not checking if actors have datasets. [#209](https://github.com/ansys/ansys-tools-visualization-interface/pull/209)


## [0.6.1](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.6.1) - 2024-12-11


### Fixed

- fix: not checking if actors have datasets. [#209](https://github.com/ansys/ansys-tools-visualization-interface/pull/209)

## [0.6.0](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.6.0) - 2024-11-26


### Added

- feat: Add PyVista Qt support [#192](https://github.com/ansys/ansys-tools-visualization-interface/pull/192)


### Dependencies

- build(deps): bump pytest-cov from 5.0.0 to 6.0.0 in the test-dependencies group [#182](https://github.com/ansys/ansys-tools-visualization-interface/pull/182)
- build(deps): bump ansys-sphinx-theme from 1.1.7 to 1.2.0 in the doc-dependencies group [#183](https://github.com/ansys/ansys-tools-visualization-interface/pull/183)
- build(deps): update websockets requirement from(14,>=12.0 to >=12.0,<15 in the general-dependencies group [#188](https://github.com/ansys/ansys-tools-visualization-interface/pull/188)
- build(deps): bump codecov/codecov-action from 4 to 5 [#190](https://github.com/ansys/ansys-tools-visualization-interface/pull/190)
- build(deps): bump pyside6 from 6.7.3 to 6.8.0.2 in the general-dependencies group [#193](https://github.com/ansys/ansys-tools-visualization-interface/pull/193)
- build(deps): bump ansys-sphinx-theme from 1.2.0 to 1.2.2 in the doc-dependencies group [#194](https://github.com/ansys/ansys-tools-visualization-interface/pull/194)


### Maintenance

- chore: update CHANGELOG for v0.5.0 [#181](https://github.com/ansys/ansys-tools-visualization-interface/pull/181)
- maint: Update AUTHORS [#184](https://github.com/ansys/ansys-tools-visualization-interface/pull/184)
- [pre-commit.ci] pre-commit autoupdate [#186](https://github.com/ansys/ansys-tools-visualization-interface/pull/186), [#189](https://github.com/ansys/ansys-tools-visualization-interface/pull/189), [#191](https://github.com/ansys/ansys-tools-visualization-interface/pull/191), [#195](https://github.com/ansys/ansys-tools-visualization-interface/pull/195)

## [0.5.0](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.5.0) - 2024-10-31


### Added

- feat: add changelog and vulnerability check [#58](https://github.com/ansys/ansys-tools-visualization-interface/pull/58)
- feat: add dynamic scraper on docs [#86](https://github.com/ansys/ansys-tools-visualization-interface/pull/86)
- feat: Add interactive documentation [#92](https://github.com/ansys/ansys-tools-visualization-interface/pull/92)
- feat: Remove buttons on screenshot and static docs [#94](https://github.com/ansys/ansys-tools-visualization-interface/pull/94)
- feat: Add plane clip slider [#95](https://github.com/ansys/ansys-tools-visualization-interface/pull/95)
- feat: Add screenshot button [#96](https://github.com/ansys/ansys-tools-visualization-interface/pull/96)
- feat!: Add hover capabilities [#98](https://github.com/ansys/ansys-tools-visualization-interface/pull/98)
- feat: Add show/hide button for buttons [#99](https://github.com/ansys/ansys-tools-visualization-interface/pull/99)
- feat: allow for multi_colors argument in plotting options [#118](https://github.com/ansys/ansys-tools-visualization-interface/pull/118)
- fix: preserve access order using dictionary and adapt show to already existing objects [#175](https://github.com/ansys/ansys-tools-visualization-interface/pull/175)
- feat: Add StructuredGrid support [#180](https://github.com/ansys/ansys-tools-visualization-interface/pull/180)


### Changed

- [pre-commit.ci] pre-commit autoupdate [#53](https://github.com/ansys/ansys-tools-visualization-interface/pull/53), [#70](https://github.com/ansys/ansys-tools-visualization-interface/pull/70), [#83](https://github.com/ansys/ansys-tools-visualization-interface/pull/83), [#85](https://github.com/ansys/ansys-tools-visualization-interface/pull/85), [#89](https://github.com/ansys/ansys-tools-visualization-interface/pull/89), [#90](https://github.com/ansys/ansys-tools-visualization-interface/pull/90), [#101](https://github.com/ansys/ansys-tools-visualization-interface/pull/101), [#109](https://github.com/ansys/ansys-tools-visualization-interface/pull/109), [#115](https://github.com/ansys/ansys-tools-visualization-interface/pull/115), [#123](https://github.com/ansys/ansys-tools-visualization-interface/pull/123)
- ci: enable proper Codecov upload [#68](https://github.com/ansys/ansys-tools-visualization-interface/pull/68)
- maint: Add CODEOWNERS file [#76](https://github.com/ansys/ansys-tools-visualization-interface/pull/76)
- maint: Add project URLs to toml [#77](https://github.com/ansys/ansys-tools-visualization-interface/pull/77)
- maint: Upload PDF documentation [#80](https://github.com/ansys/ansys-tools-visualization-interface/pull/80)
- fix: Add details to contributing guide [#81](https://github.com/ansys/ansys-tools-visualization-interface/pull/81)
- maint: Upload to PyPI as trusted publisher [#82](https://github.com/ansys/ansys-tools-visualization-interface/pull/82)
- Added postprocessing visualization example. [#112](https://github.com/ansys/ansys-tools-visualization-interface/pull/112)
- maint: Drop 3.9 support [#122](https://github.com/ansys/ansys-tools-visualization-interface/pull/122)


### Fixed

- fix: Ignore pickle vulnerability [#62](https://github.com/ansys/ansys-tools-visualization-interface/pull/62)
- fix: Fix support for interactive documentation [#63](https://github.com/ansys/ansys-tools-visualization-interface/pull/63)
- fix: usage of global vars throughout the library [#65](https://github.com/ansys/ansys-tools-visualization-interface/pull/65)
- fix: Off_screen not working properly [#71](https://github.com/ansys/ansys-tools-visualization-interface/pull/71)
- fix: Bug in MeshObject clipping [#73](https://github.com/ansys/ansys-tools-visualization-interface/pull/73)
- fix: Rename built in shadowing variables [#75](https://github.com/ansys/ansys-tools-visualization-interface/pull/75)
- fix: dynamic scraper via vtk-osmesa [#88](https://github.com/ansys/ansys-tools-visualization-interface/pull/88)
- fix: Search not working [#93](https://github.com/ansys/ansys-tools-visualization-interface/pull/93)
- fix: Buttons still appearing in doc [#97](https://github.com/ansys/ansys-tools-visualization-interface/pull/97)
- fix: Vue version alignment [#103](https://github.com/ansys/ansys-tools-visualization-interface/pull/103)
- fix: Hovering issues [#104](https://github.com/ansys/ansys-tools-visualization-interface/pull/104)
- fix: Allow PyVista HTML jupyter backend [#119](https://github.com/ansys/ansys-tools-visualization-interface/pull/119)
- fix: Remove Jupyter warning [#135](https://github.com/ansys/ansys-tools-visualization-interface/pull/135)
- fix: Missing support for unstructured grid types [#140](https://github.com/ansys/ansys-tools-visualization-interface/pull/140)
- fix: UnstructuredGrid not working with clipping plane widget [#142](https://github.com/ansys/ansys-tools-visualization-interface/pull/142)
- fix: Remove please from AUTHORS file [#154](https://github.com/ansys/ansys-tools-visualization-interface/pull/154)
- fix: Contributors file template [#156](https://github.com/ansys/ansys-tools-visualization-interface/pull/156)
- fix: update labeler and ci_cd to use email and username [#164](https://github.com/ansys/ansys-tools-visualization-interface/pull/164)
- fix: Missing non initialized variable [#165](https://github.com/ansys/ansys-tools-visualization-interface/pull/165)
- fix: handle properly multi_colors=False [#172](https://github.com/ansys/ansys-tools-visualization-interface/pull/172)
- fix: Changelog action failing on release [#178](https://github.com/ansys/ansys-tools-visualization-interface/pull/178)
- fix: Reduce import time of the library [#179](https://github.com/ansys/ansys-tools-visualization-interface/pull/179)


### Dependencies

- build(deps): bump ansys-sphinx-theme from 0.16.2 to 0.16.5 in the doc-dependencies group [#69](https://github.com/ansys/ansys-tools-visualization-interface/pull/69)
- build(deps): bump pytest from 8.2.1 to 8.2.2 in the test-dependencies group [#72](https://github.com/ansys/ansys-tools-visualization-interface/pull/72)
- build(deps): bump the doc-dependencies group with 2 updates [#84](https://github.com/ansys/ansys-tools-visualization-interface/pull/84), [#121](https://github.com/ansys/ansys-tools-visualization-interface/pull/121), [#128](https://github.com/ansys/ansys-tools-visualization-interface/pull/128), [#176](https://github.com/ansys/ansys-tools-visualization-interface/pull/176)
- build(deps): bump jupytext from 1.16.2 to 1.16.3 in the general-dependencies group [#100](https://github.com/ansys/ansys-tools-visualization-interface/pull/100)
- build(deps): bump pytest from 8.2.2 to 8.3.1 in the test-dependencies group [#105](https://github.com/ansys/ansys-tools-visualization-interface/pull/105)
- build(deps): bump the doc-dependencies group with 3 updates [#106](https://github.com/ansys/ansys-tools-visualization-interface/pull/106), [#124](https://github.com/ansys/ansys-tools-visualization-interface/pull/124), [#167](https://github.com/ansys/ansys-tools-visualization-interface/pull/167)
- build(deps): bump pytest from 8.3.1 to 8.3.2 in the test-dependencies group [#113](https://github.com/ansys/ansys-tools-visualization-interface/pull/113)
- build(deps): bump sphinx-autoapi from 3.2.0 to 3.2.1 in the doc-dependencies group [#114](https://github.com/ansys/ansys-tools-visualization-interface/pull/114)
- build(deps): bump jupytext from 1.16.3 to 1.16.4 in the general-dependencies group [#120](https://github.com/ansys/ansys-tools-visualization-interface/pull/120)
- build(deps): bump ansys/actions from 6 to 7 [#125](https://github.com/ansys/ansys-tools-visualization-interface/pull/125)
- build(deps): bump ansys-fluent-core from 0.22.0 to 0.24.0 in the general-dependencies group [#127](https://github.com/ansys/ansys-tools-visualization-interface/pull/127)
- build(deps): bump the general-dependencies group with 2 updates [#131](https://github.com/ansys/ansys-tools-visualization-interface/pull/131)
- build(deps): bump sphinx-autoapi from 3.2.1 to 3.3.1 in the doc-dependencies group [#137](https://github.com/ansys/ansys-tools-visualization-interface/pull/137)
- build(deps): bump ansys-fluent-core from 0.24.2 to 0.25.0 in the general-dependencies group [#143](https://github.com/ansys/ansys-tools-visualization-interface/pull/143)
- build(deps): bump ansys-sphinx-theme from 1.0.7 to 1.0.8 in the doc-dependencies group [#144](https://github.com/ansys/ansys-tools-visualization-interface/pull/144)
- build(deps): bump ansys-fluent-core from 0.25.0 to 0.26.0 in the general-dependencies group [#146](https://github.com/ansys/ansys-tools-visualization-interface/pull/146)
- build(deps): bump pytest from 8.3.2 to 8.3.3 in the test-dependencies group [#147](https://github.com/ansys/ansys-tools-visualization-interface/pull/147)
- build(deps): bump ansys-sphinx-theme from 1.0.8 to 1.0.11 in the doc-dependencies group [#149](https://github.com/ansys/ansys-tools-visualization-interface/pull/149)
- build(deps): bump sphinx-autoapi from 3.3.1 to 3.3.2 in the doc-dependencies group [#151](https://github.com/ansys/ansys-tools-visualization-interface/pull/151)
- build(deps): bump ansys-sphinx-theme from 1.0.11 to 1.1.2 in the doc-dependencies group [#158](https://github.com/ansys/ansys-tools-visualization-interface/pull/158)
- build(deps): bump ansys-fluent-core from 0.26.0 to 0.26.1 in the general-dependencies group [#166](https://github.com/ansys/ansys-tools-visualization-interface/pull/166)
- build(deps): bump ansys-sphinx-theme from 1.1.3 to 1.1.6 in the doc-dependencies group [#171](https://github.com/ansys/ansys-tools-visualization-interface/pull/171)


### Documentation

- build(deps): bump ansys-sphinx-theme from 1.0.5 to 1.0.7 in the doc-dependencies group [#132](https://github.com/ansys/ansys-tools-visualization-interface/pull/132)


### Maintenance

- [pre-commit.ci] pre-commit autoupdate [#126](https://github.com/ansys/ansys-tools-visualization-interface/pull/126), [#129](https://github.com/ansys/ansys-tools-visualization-interface/pull/129), [#133](https://github.com/ansys/ansys-tools-visualization-interface/pull/133), [#138](https://github.com/ansys/ansys-tools-visualization-interface/pull/138), [#145](https://github.com/ansys/ansys-tools-visualization-interface/pull/145), [#148](https://github.com/ansys/ansys-tools-visualization-interface/pull/148), [#150](https://github.com/ansys/ansys-tools-visualization-interface/pull/150), [#152](https://github.com/ansys/ansys-tools-visualization-interface/pull/152), [#163](https://github.com/ansys/ansys-tools-visualization-interface/pull/163), [#168](https://github.com/ansys/ansys-tools-visualization-interface/pull/168), [#174](https://github.com/ansys/ansys-tools-visualization-interface/pull/174), [#177](https://github.com/ansys/ansys-tools-visualization-interface/pull/177)
- fix: Remove deprecated name checking action [#159](https://github.com/ansys/ansys-tools-visualization-interface/pull/159)
- maint: add hacktoberfest labels [#161](https://github.com/ansys/ansys-tools-visualization-interface/pull/161)

This project uses [towncrier](https://towncrier.readthedocs.io/) and the changes for the upcoming release can be found in [this link](https://github.com/ansys/ansys-tools-visualization-interface/tree/main/doc/changelog.d/).

<!-- towncrier release notes start -->

## [0.14.2](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.14.2) - November 30, 2026


### Maintenance

- Chore: remove upper bound on websockets dependency [#649](https://github.com/ansys/ansys-tools-visualization-interface/pull/649)

## [0.14.1](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.14.1) - September 25, 2026


### Fixed

- Fix: Change the default base plane edge color to silver [#611](https://github.com/ansys/ansys-tools-visualization-interface/pull/611)

## [0.14.0](https://github.com/ansys/ansys-tools-visualization-interface/releases/tag/v0.14.0) - July 22, 2026


### Added

- Feat: Move and improve USD to HTML logic to visualization interface [#575](https://github.com/ansys/ansys-tools-visualization-interface/pull/575)


### Fixed

- Fix: interactive docs [#523](https://github.com/ansys/ansys-tools-visualization-interface/pull/523)
- Fix: auto-detect Jupyter kernel to avoid blank trame renders [#548](https://github.com/ansys/ansys-tools-visualization-interface/pull/548)
- Fix: Temporarily exclude fluent example from building in the examples [#550](https://github.com/ansys/ansys-tools-visualization-interface/pull/550)
- Fix: Codespell [#553](https://github.com/ansys/ansys-tools-visualization-interface/pull/553)
- Fix: Use PyVista optional dependency [#558](https://github.com/ansys/ansys-tools-visualization-interface/pull/558)
- Fix: Qt CI issues [#572](https://github.com/ansys/ansys-tools-visualization-interface/pull/572)
- Fix: Bump USD version [#577](https://github.com/ansys/ansys-tools-visualization-interface/pull/577)


### Documentation

- Chore: update CHANGELOG for v0.13.0 [#516](https://github.com/ansys/ansys-tools-visualization-interface/pull/516)
- Chore: update CHANGELOG for v0.13.1 [#519](https://github.com/ansys/ansys-tools-visualization-interface/pull/519)
- Chore: update CHANGELOG for v0.13.2 [#531](https://github.com/ansys/ansys-tools-visualization-interface/pull/531)
- Chore: update CHANGELOG for v0.13.3 [#533](https://github.com/ansys/ansys-tools-visualization-interface/pull/533)


### Dependencies

- Build(deps): bump ansys/actions from 10.2.12 to 10.3.0 [#520](https://github.com/ansys/ansys-tools-visualization-interface/pull/520)
- Build(deps): update trame-vtk requirement from !=2.8.16,<2.11.8,>=2.8.7 to >=2.8.7,!=2.8.16,<2.11.9 in the general-dependencies group [#521](https://github.com/ansys/ansys-tools-visualization-interface/pull/521)
- Build(deps-dev): bump sphinx-gallery from 0.20.0 to 0.21.0 in the doc-dependencies group across 1 directory [#522](https://github.com/ansys/ansys-tools-visualization-interface/pull/522)
- Build(deps): bump actions/labeler from 6.0.1 to 6.1.0 [#524](https://github.com/ansys/ansys-tools-visualization-interface/pull/524)
- Build(deps): bump pyvista from 0.47.3 to 0.48.0 in the pyvista group [#525](https://github.com/ansys/ansys-tools-visualization-interface/pull/525)
- Build(deps-dev): bump jupytext from 1.19.1 to 1.19.2 in the general-dependencies group [#527](https://github.com/ansys/ansys-tools-visualization-interface/pull/527)
- Build(deps): bump ansys/actions from 10.3.0 to 10.3.1 [#528](https://github.com/ansys/ansys-tools-visualization-interface/pull/528)
- Build(deps): bump pyvista from 0.48.0 to 0.48.2 in the pyvista group across 1 directory [#529](https://github.com/ansys/ansys-tools-visualization-interface/pull/529)
- Build(deps): bump codecov/codecov-action from 6.0.0 to 6.0.1 [#535](https://github.com/ansys/ansys-tools-visualization-interface/pull/535)
- Build(deps-dev): bump the general-dependencies group across 1 directory with 2 updates [#536](https://github.com/ansys/ansys-tools-visualization-interface/pull/536), [#563](https://github.com/ansys/ansys-tools-visualization-interface/pull/563)
- Build(deps-dev): bump ansys-sphinx-theme from 1.7.2 to 1.8.0 in the doc-dependencies group [#537](https://github.com/ansys/ansys-tools-visualization-interface/pull/537)
- Build(deps): bump pyvista from 0.48.2 to 0.48.4 in the pyvista group across 1 directory [#538](https://github.com/ansys/ansys-tools-visualization-interface/pull/538)
- Build(deps): bump ansys/actions from 10.3.1 to 10.3.2 [#540](https://github.com/ansys/ansys-tools-visualization-interface/pull/540)
- Build(deps-dev): bump ansys-fluent-core from 0.38.1 to 0.39.0 in the general-dependencies group [#541](https://github.com/ansys/ansys-tools-visualization-interface/pull/541)
- Build(deps-dev): bump ansys-sphinx-theme from 1.8.0 to 1.8.2 in the doc-dependencies group [#542](https://github.com/ansys/ansys-tools-visualization-interface/pull/542)
- Build(deps): bump actions/checkout from 6.0.2 to 6.0.3 [#544](https://github.com/ansys/ansys-tools-visualization-interface/pull/544)
- Build(deps): bump codecov/codecov-action from 6.0.1 to 7.0.0 [#546](https://github.com/ansys/ansys-tools-visualization-interface/pull/546)
- Build(deps): update trame-vtk requirement from !=2.8.16,<2.11.9,>=2.8.7 to >=2.8.7,!=2.8.16,<2.11.10 in the general-dependencies group [#547](https://github.com/ansys/ansys-tools-visualization-interface/pull/547)
- Build(deps-dev): bump pytest from 9.0.3 to 9.1.0 in the test-dependencies group [#551](https://github.com/ansys/ansys-tools-visualization-interface/pull/551)
- Build(deps): bump actions/checkout from 6.0.3 to 7.0.0 [#552](https://github.com/ansys/ansys-tools-visualization-interface/pull/552)
- Build(deps): bump actions/cache from 5.0.5 to 6.1.0 [#554](https://github.com/ansys/ansys-tools-visualization-interface/pull/554)
- Build(deps-dev): bump pytest from 9.1.0 to 9.1.1 in the test-dependencies group [#556](https://github.com/ansys/ansys-tools-visualization-interface/pull/556)
- Build(deps-dev): bump ansys-sphinx-theme from 1.8.2 to 1.9.0 in the doc-dependencies group [#557](https://github.com/ansys/ansys-tools-visualization-interface/pull/557)
- Build(deps): bump ansys/actions/doc-deploy-dev from 10.3.2 to 10.3.3 [#560](https://github.com/ansys/ansys-tools-visualization-interface/pull/560)
- Build(deps): bump ansys/actions/check-actions-security from 10.3.2 to 10.3.3 [#561](https://github.com/ansys/ansys-tools-visualization-interface/pull/561)
- Build(deps): bump ansys/actions/check-vulnerabilities from 10.3.2 to 10.3.3 [#562](https://github.com/ansys/ansys-tools-visualization-interface/pull/562)
- Build(deps): bump ansys/actions/doc-deploy-stable from 10.3.2 to 10.3.3 [#564](https://github.com/ansys/ansys-tools-visualization-interface/pull/564)
- Build(deps): bump ansys/actions/doc-style from 10.3.2 to 10.3.3 [#565](https://github.com/ansys/ansys-tools-visualization-interface/pull/565)
- Build(deps): bump ansys/actions/tests-pytest from 10.3.2 to 10.3.3 [#566](https://github.com/ansys/ansys-tools-visualization-interface/pull/566)
- Build(deps): bump ansys/actions/doc-build from 10.3.2 to 10.3.3 [#567](https://github.com/ansys/ansys-tools-visualization-interface/pull/567)
- Build(deps): bump ansys/actions/doc-deploy-changelog from 10.3.2 to 10.3.3 [#568](https://github.com/ansys/ansys-tools-visualization-interface/pull/568)
- Build(deps): bump ansys/actions/doc-changelog from 10.3.2 to 10.3.3 [#569](https://github.com/ansys/ansys-tools-visualization-interface/pull/569)
- Build(deps): bump ansys/actions/build-wheelhouse from 10.3.2 to 10.3.3 [#570](https://github.com/ansys/ansys-tools-visualization-interface/pull/570)
- Build(deps): bump the actions group with 3 updates [#574](https://github.com/ansys/ansys-tools-visualization-interface/pull/574)
- Build(deps-dev): bump ansys-fluent-core from 0.40.1 to 0.40.2 in the general-dependencies group [#578](https://github.com/ansys/ansys-tools-visualization-interface/pull/578)
- Build(deps): bump the actions group with 12 updates [#579](https://github.com/ansys/ansys-tools-visualization-interface/pull/579)


### Maintenance

- [pre-commit.ci] pre-commit autoupdate [#518](https://github.com/ansys/ansys-tools-visualization-interface/pull/518), [#526](https://github.com/ansys/ansys-tools-visualization-interface/pull/526), [#534](https://github.com/ansys/ansys-tools-visualization-interface/pull/534), [#539](https://github.com/ansys/ansys-tools-visualization-interface/pull/539), [#543](https://github.com/ansys/ansys-tools-visualization-interface/pull/543), [#559](https://github.com/ansys/ansys-tools-visualization-interface/pull/559), [#573](https://github.com/ansys/ansys-tools-visualization-interface/pull/573), [#576](https://github.com/ansys/ansys-tools-visualization-interface/pull/576)
- Chore: Update missing or outdated files [#549](https://github.com/ansys/ansys-tools-visualization-interface/pull/549)
- Maint: Group dependabot actions updates [#571](https://github.com/ansys/ansys-tools-visualization-interface/pull/571)


### Test

- [pre-commit.ci] pre-commit autoupdate [#545](https://github.com/ansys/ansys-tools-visualization-interface/pull/545)
