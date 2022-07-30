see also: https://github.com/mitsuyoshi-yamazaki/ALifeLab/wiki/Dependencies

```shell
$ yarn upgrade --latest
warning rollup-plugin-commonjs@10.1.0: This package has been deprecated and is no longer maintained. Please use @rollup/plugin-commonjs.
warning rollup-plugin-node-resolve@5.2.0: This package has been deprecated and is no longer maintained. Please use @rollup/plugin-node-resolve.

$ yarn remove rollup-plugin-commonjs
$ yarn remove rollup-plugin-node-resolve
$ yarn add "@rollup/plugin-commonjs" --dev
$ yarn add "rollup-plugin-commonjs" --dev
$ yarn add "@rollup/plugin-node-resolve" --dev
$ yarn add "rollup-plugin-node-resolve" --dev

$ yarn upgrade --latest
```