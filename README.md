<div align="center">
  <div style="display: flex; align-items: center; justify-content: center; gap: 8px;">
    <img src="https://raw.githubusercontent.com/quarkiverse/.github/main/assets/images/quarkus.svg" alt="Quarkus logo" style="height: 70px; width: auto;">
    <img src="https://raw.githubusercontent.com/quarkiverse/.github/main/assets/images/plus-sign.svg" alt="Plus sign" style="height: 70px; width: auto;">
    <img src="https://raw.githubusercontent.com/quarkiverse/quarkus-shedlock/main/docs/modules/ROOT/assets/images/shedlock.png" alt="Shedlock logo" style="height: 70px; width: auto;">
  </div>

  <h1>Quarkus Shedlock</h1>
</div>

<br>

[![Version](https://img.shields.io/maven-central/v/io.quarkiverse.shedlock/quarkus-shedlock-parent?logo=apache-maven&style=flat-square)](https://central.sonatype.com/artifact/io.quarkiverse.shedlock/quarkus-shedlock-parent)
[![License](https://img.shields.io/badge/License-Apache%202.0-yellow.svg?style=flat-square)](https://opensource.org/licenses/Apache-2.0)
[![Build](https://github.com/quarkiverse/quarkus-shedlock/actions/workflows/build.yml/badge.svg)](https://github.com/quarkiverse/quarkus-shedlock/actions/workflows/build.yml)

<!-- ALL-CONTRIBUTORS-BADGE:START - Do not remove or modify this section -->
[![All Contributors](https://img.shields.io/badge/all_contributors-3-orange.svg?style=flat-square)](#contributors-)
<!-- ALL-CONTRIBUTORS-BADGE:END -->

# Overview
ShedLock makes sure that your scheduled tasks are executed at most once at the same time. If a task is being executed on one node, it acquires a lock which prevents execution of the same task from another node (or thread). Please note, that if one task is already being executed on one node, execution on other nodes does not wait, it is simply skipped.

## Documentation

The documentation for this extension can be found [here](https://docs.quarkiverse.io/quarkus-shedlock/dev/index.html).

## Compatibility

| Quarkus Shedlock version | Quarkus version | Branch |
| ------------------------ | --------------- | ------ |
| 0.0.x                    | 3.34.3+         | `3.x`  |
| next release from `main` | 4.0.1+          | `main` |

`main` targets Quarkus 4 and requires JDK 21. If you are still on Quarkus 3, stay on 0.0.x, which is maintained from the `3.x` branch.



## Contributors ✨

Thanks goes to these wonderful people ([emoji key](https://allcontributors.org/docs/en/emoji-key)):

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/dcdh"><img src="https://avatars.githubusercontent.com/u/5189615?v=4?s=100" width="100px;" alt="Damien Clément d'Huart"/><br /><sub><b>Damien Clément d'Huart</b></sub></a><br /><a href="https://github.com/quarkiverse/quarkus-shedlock/commits?author=dcdh" title="Code">💻</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://programm.i.ng"><img src="https://avatars.githubusercontent.com/u/11370663?v=4?s=100" width="100px;" alt="Awulonu, Solomon Chidozie"/><br /><sub><b>Awulonu, Solomon Chidozie</b></sub></a><br /><a href="https://github.com/quarkiverse/quarkus-shedlock/commits?author=solomonawulonu" title="Code">💻</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://melloware.com"><img src="https://avatars.githubusercontent.com/u/4399574?v=4?s=100" width="100px;" alt="Melloware"/><br /><sub><b>Melloware</b></sub></a><br /><a href="https://github.com/quarkiverse/quarkus-shedlock/commits?author=melloware" title="Code">💻</a> <a href="#maintenance-melloware" title="Maintenance">🚧</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind welcome!
