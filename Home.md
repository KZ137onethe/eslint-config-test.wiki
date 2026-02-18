欢迎来到 wiki，下面是是一些代码片段，用于 eslint 快速配置使用的。

## 开始

需要安装 eslint 和 @antfu/eslint-config 这两个库

```shell
pnpm add eslint @antfu/eslint-confi -D
```

## Typescript

* 简易版配置

```javascript
import antfu from "@antfu/eslint-config";

export default antfu(
  {
    type: "app", // 按情况选择 app 或者 lib
    // 忽略检查的文件
    ignores: [],
    gitignore: true,
    stylistic: {
      // 缩进为 2
      indent: 2,
      // 使用双引号
      quotes: "double",
      // 需要分号
      semi: true,
    },
    javascript: undefined,
    ...typescript("on"),
  },
  {
    rules: {
      "style/quote-props": ["error", "as-needed"],
      "style/max-len": [
        "error",
        {
          code: 100,
          tabWidth: 2,
        },
      ],
      "prefer-const": "warn",
      "no-unused-vars": "off",
      "unused-imports/no-unused-vars": "warn",
      "no-console": ["warn", { allow: ["warn", "error"] }],
    },
  },
);
```

