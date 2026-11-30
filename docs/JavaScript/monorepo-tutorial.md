# Monorepo教程

## NPM Workspace

1. 创建项目

```
mkdir npm-monorepo-example && cd npm-monorepo-example
npm init -y
```

修改package.json，增加如下内容：

```json
{
    ......
    "private": true,
    "workspaces": ["packages/*"]
}
```

2. 创建utils包

```
mkdir -p packages/utils && cd packages/utils
npm init -y
```

编辑package.json，修改项目名称：

```json
{
  "name": "@app/utils",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\""
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "commonjs"
}
```

新增packages/utils/index.js:

```js
module.exports = {
    greet: (name) => `Hello, ${name}`
}
```

3. 创建api包

```
mkdir -p packages/api && cd packages/api
npm init -y
```

编辑package.json，修改项目名称，并添加utils的依赖：

```json
{
  "name": "@app/api",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\""
  },
  "dependencies": {
      "@app/utils": "*"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "commonjs"
}
```

新增packages/api/index.js:

```js
const { greet } = require("@app/utils");

console.log(greet("npm workspace"));
```

4. 回到根目录运行命令：

```
npm install
node packages/api/index.js
# 执行packages中的test脚本
npm run test --workspaces
```

## PNPM Workspace

1. 创建项目

```
npm install -g pnpm

mkdir pnpm-monorepo-example && cd pnpm-monorepo-example
pnpm init
```

2. 创建pnpm-workspace.yaml:

```yaml
packages:
  - "packages/*"
```

3. 创建utils包

```
mkdir -p packages/utils && cd packages/utils
pnpm init
```

修改package.json，并和前面的NPM Workspace一样创建index.js：

```json
{
  "name": "@app/utils",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "commonjs"
}
```

4. 创建api包：

```
mkdir -p packages/api && cd packages/api
pnpm init
```

在package.json中引入依赖略有不同：

```json
{
  "name": "@app/api",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "dependencies": {
      "@app/utils": "workspace:*"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "commonjs"
}
```

5. 然后回到根目录，运行下面命令：

```
pnpm install
node packages/api/index.js
```

#### 参考资料

- [NPM Workspaces: The Simplest Monorepo Setup](https://www.youtube.com/watch?v=9lMajk0U_Yg)
- [PNPM Workspaces Deep Dive 🚀 Fast Monorepo Setup](https://www.youtube.com/watch?v=2cW7aQ7CQcA)
