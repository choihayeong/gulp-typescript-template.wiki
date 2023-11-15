# Setting gulpfile.ts
## 파일 구조
```
\ (root)
└ build
└ src
```

## tsconfig.json 파일
- 터미널에 해당 명령어 입력하면 자동 생성됨
```bash
tsc --init
```
```json
{
  "compilerOptions": {
    "target": "es2016",
    "module": "commonjs",
    "outDir": "build",
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "strict": true,
    "noImplicitAny": true,
  },
  "include": ["src/app.ts"]
}
```

## express.js 적용
- express 적용하기 위해 다음과 같이 설치 필요
```bash
npm i --save-dev express
npm i --save-dev @types/express
```
- app.ts 파일
```typescript
// app.ts
import express from "express";

const app = express();

const PORT = 3030;

app.set('views', '${ __dirname }/build');
app.engine('html', require('ejs').renderFile);
app.set('view engine', 'html');
app.use('/', express.static(`${__dirname}/build`));
app.get('/', (req, res) => {
	res.render('index', {});
});

app.listen(PORT, () => {
  console.log(`Listening on port ${PORT}`);
});
```

## gulpfile.ts 생성
```typescript
// gulpfile.ts
import { dest, lastRun, parallel, series, src, watch } from "gulp";
import nodemon from "gulp-nodemon";
import ts from "gulp-typescript";

const tsProject = ts.createProject("tsconfig.json");
const tsConfig = tsProject.config;
const OUT_PATH = tsConfig.compilerOptions.outDir as string;
const TRANSPILE_PATH = tsConfig.include || "./src/**/*.ts";

const transpile = () => 
  src(TRANSPILE_PATH, {
    allowEmpty:  true,
    since: lastRun(transpile),
    sourcemaps: true,
  }).pipe(tsProject())
    .pipe(
      dest(OUT_PATH, {
        sourcemaps: ".",
      }),
    );

export default series(transpile); // 터미널에 gulp만 쳐도 작동
```

### watch 설정하는 방법
- nodemon을 이용한 watch
```typescript
// gulpfile.ts
// ...
const start = () => {
  const nodemonStream = nodemon({
    delay: 500,
    ext: "ts",
    script: OUT_PATH,
    watch: ["src"],
  });

  nodemonStream.on("restart", () => {
    console.log("Restart event nodemon");

    transpile();
  })
}
// ...
```
- gulp에 내장된 watch
```typescript
// gulpfile.ts
// ...
const watching = () => {
  watch(TRANSPILE_PATH, transpile);

  /* watch().on("change", (path) => {
    // 파일 변경 이벤트
  });

  watch().on("add", (path) => {
    // 파일 추가 이벤트
  });

  watch().on("unlink", (path) => {
    // 파일 삭제 이벤트
  }); */
}
// ...
```

### del
```typescript
// gulpfile.ts
import deleteAsync from "del";

const clean = async() => await deleteAsync(["build"]);
```

### gulp script 실행
```typescript
// gulpfile.ts
// ...

// export default series(transpile);
exports.default = series(transpile, watching); // 터미널에 gulp만 쳐도 작동
exports.dev = series(transpile, watching); // 터미널에 gulp dev 입력 : 개발환경 작업
exports.build = series(clean, transpile); // 터미널에 gulp build 입력 : 산출물 생성
exports.clean = series(clean); // 터미널에 gulp clean 입력 : build 파일 모두 삭제
```

### ejs
- 파일 구조
```
\ (root)
└ src
  └ html
    └ include
      include.html
    index.html
```

- including files (e.g. a seperated file for ```<head></head>``` tags) in /src/html/index.html
```html
<!-- /src/html/include/include.html -->
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Gulp Setting with TS</title>
</head>
```

```html
<!-- /src/html/index.html -->
<!DOCTYPE html>
<html lang="en">
  <%- include('./include/include.html') %>
<body></body>
</html>
```

```typescript
const ejs = require("gulp-ejs");

const ASSETS_PATH = {
  HTML: {
    src: "./src/html/*",
    dest: "./build/html/",
  },
};

const html = () =>
  src(ASSETS_PATH.HTML.src)
    .pipe(dest(ASSETS_PATH.HTML.dest));

const gulpEJS = () =>
  src(ASSETS_PATH.HTML.src)
    .pipe(ejs())
    .pipe(dest(ASSETS_PATH.HTML.dest));
```

- watch 추가
```typescript
const watching = () => {
  watch(TRANSPILE_PATH, transpile);
  watch(ASSETS_PATH.HTML.src + "*", gulpEJS);
}
```

- gulp script 추가
```typescript
exports.default = series(transpile, parallel(watching, html, gulpEJS));
exports.build = series(clean, transpile, parallel(watching, html, gulpEJS));
```

### scss
```typescript
import dartSass from "sass";
import gulpSass from "gulp-sass";

const sass = gulpSass(dartSass);

const ASSETS_PATH = {
  // ...
  SCSS: {
    src: "./src/assets/scss/style.scss",
    dest: "./build/assets/css/",
    watch: "./src/assets/scss/**/*.scss",
  },
}

const style = () =>
  src(ASSETS_PATH.SCSS.src)
    .pipe(sass().on("error", sass.logError))
    .pipe(dest(ASSETS_PATH.SCSS.dest));
```

- watch 추가
```typescript
const watching = () => {
  watch(TRANSPILE_PATH, transpile);
  watch(ASSETS_PATH.HTML.src + "*", gulpEJS);
  watch(ASSETS_PATH.SCSS.watch, style);
}
```

- gulp script 추가
```typescript
exports.default = series(transpile, parallel(watching, html, gulpEJS, style));
exports.build = series(clean, transpile, parallel(watching, html, gulpEJS, style));
```

### browserify
```typescript
const browserify = require("browserify");
const source = require("vinyl-source-stream");
const tsify = require("tsify");

const ASSETS_PATH = {
  // ...
  SCRIPT: {
    src: "./src/assets/scripts/common.ts",
    dest: "./assets/scripts/bundle.js",
    watch: "./src/assets/scripts/**/*.ts",
  },
}

const getBrowserScript = () => 
  browserify({
    basedir: ".",
    debug: true,
    entries: [ASSETS_PATH.SCRIPT.src],
    cache: {},
    packageCache: {},
  }).plugin(tsify)
  .bundle()
  .pipe(source(ASSETS_PATH.SCRIPT.dest))
  .pipe(dest("build"));
```

- watch 추가
```typescript
const watching = () => {
  watch(TRANSPILE_PATH, transpile);
  watch(ASSETS_PATH.HTML.src + "*", gulpEJS);
  watch(ASSETS_PATH.SCSS.watch, style);
  watch(ASSETS_PATH.SCRIPT.watch, getBrowserScript);
}
```

- gulp script 추가
```typescript
exports.default = series(transpile, parallel(watching, html, gulpEJS, style, getBrowserScript));
exports.build = series(clean, transpile, parallel(watching, html, gulpEJS, style, getBrowserScript));
```

### gulp-imagemin
```typescript
import imagemin from "gulp-imagemin";

const ASSETS_PATH = {
  // ...
  IMAGE: {
    src: "./src/assets/images/*",
    dest: "./build/assets/images/",
  }
}

const images = () => 
  src(ASSETS_PATH.IMAGE.src)
    .pipe(imagemin())
    .pipe(dest(ASSETS_PATH.IMAGE.dest));
```

- gulp script 추가
```typescript
exports.default = series(transpile, parallel(watching, html, gulpEJS, style, getBrowserScript, images));
exports.build = series(clean, transpile, parallel(watching, html, gulpEJS, style, getBrowserScript, images));
```

### broswerSync
```typescript
const browserSync = require("browser-sync").create();

const BrowserSync = () => {
  return new Promise<void>(resolve => {
    browserSync.init({
      // server: {
      //   baseDir: "./"
      // },
      proxy: "http://localhost:3030"
    });
    resolve();
  });
}
```

- watch에 change 콜백 함수 추가 (```browserSync.reload```)
```typescript
const watching = () => {
  watch(TRANSPILE_PATH, transpile).on("change", browserSync.reload);
  watch(ASSETS_PATH.HTML.src + "*", gulpEJS).on("change", browserSync.reload);
  watch(ASSETS_PATH.SCSS.watch, style).on("change", browserSync.reload);
  watch(ASSETS_PATH.SCRIPT.watch, getBrowserScript).on("change", browserSync.reload);
}
```

- gulp script 추가
```typescript
exports.default = series(transpile, parallel(watching, html, gulpEJS, style, getBrowserScript, images, BrowserSync));
exports.build = series(clean, transpile, parallel(watching, html, gulpEJS, style, getBrowserScript, images, BrowserSync));
```

### gulp script 정리
```typescript
const assets = parallel([html, gulpEJS, style, images, getBrowserScript]);
const liveServer = parallel([watching, gulpEJS, BrowserSync, serverStart]);

exports.default = series(transpile, parallel(liveServer, assets));
exports.build = series(clean, assets);
exports.clean = series(clean);
```

### 참고 링크
- <a href="https://velog.io/@gingaminga/Gulp로-백엔드-개발환경-구축하기-Feat.-Express.js-Typescript">Gulp로 백엔드 개발환경 구축하기 Feat. Express.js Typescript </a>
- <a href="https://www.typescriptlang.org/docs/handbook/gulp.html">TypeScript handbook : gulp</a>