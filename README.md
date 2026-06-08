# Stewart Platform MJCF

> [!IMPORTANT]
> Requires MuJoCo 2.2.2 or later.

<p align="center">
  <img src="stewart_platform.png" width="400">
</p>

## Overview

This package provides a model of a Stewart platform (parallel robot) with the parameters listed below.

This Stewart platform is based on a robot at the MoCAR laboratory, [HUST](https://hust.edu.vn), developed by [Duc Cuong Vu](https://github.com/duccuongvu) and [Viet Khanh Nguyen](https://github.com/vietkhanh-nguyen).

## Geometry
### Base anchor points `B` (fixed frame)

| Leg | x       | y       | z      |
| --- | ------- | ------- | ------ |
| 1   |  0.4830 |  0.1294 |  0.067 |
| 2   | -0.1294 |  0.4830 |  0.067 |
| 3   | -0.3536 |  0.3536 |  0.067 |
| 4   | -0.3536 | -0.3536 |  0.067 |
| 5   | -0.1294 | -0.4830 |  0.067 |
| 6   |  0.4830 | -0.1294 |  0.067 |

### Top anchor points `T` (platform frame)

| Leg | x       | y       | z      |
| --- | ------- | ------- | ------ |
| 1   |  0.2475 |  0.2475 | -0.067 |
| 2   |  0.0906 |  0.3381 | -0.067 |
| 3   | -0.3381 |  0.0906 | -0.067 |
| 4   | -0.3381 | -0.0906 | -0.067 |
| 5   |  0.0906 | -0.3381 | -0.067 |
| 6   |  0.2475 | -0.2475 | -0.067 |


## License

This model is released under an [MIT License](LICENSE). The meshes are
simple primitive geometry (spheres and capsules) authored for this model, so no
third-party license applies.

## Changelog

- 2026-06-08: Initial release.
