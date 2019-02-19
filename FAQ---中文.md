<!-- TOC -->

- [为什么组件尺寸很大/如何做响应式适配？](#为什么组件尺寸很大如何做响应式适配)
  - [Rem](#rem)
  - [vh/vw](#vhvw)
- [为什么组件没有样式？](#为什么组件没有样式)
- [为什么组件主题定制没有生效？](#为什么组件主题定制没有生效)
- [为什么配置了`postcss-pxtorem`后，页面除了`mand-mobile`组件以外的其他部分变小了？（postcss-pxtorem的配置问题）](#为什么配置了`postcss-pxtorem`后，页面除了`mand-mobile`组件以外的其他部分变小了？（postcss-pxtorem的配置问题）)

<!-- /TOC -->



#### 为什么组件尺寸很大/如何做响应式适配？   
当页面中组件尺寸很大时，请先右键查看元素，确认元素样式单位是否为`px`，如果是`px`，可很有可能是因为适配方案没有做或者不当引起。产出包lib目录中的组件样式以`px`为单位，并且以iPhone6屏幕 “物理像素” 宽度**750**为基准 (即普通 “逻辑像素” 值的2倍大小)，这样可以方便使用者自定义适配方案。

支持的适配方案有以下两种：

##### Rem

第一步，先将`px`转换成`rem`（转换比例可根据实际情况而定），相关配置可参考[使用前准备 - Px to Rem](https://didi.github.io/mand-mobile/#/zh-CN/docs/started?anchor=%3Ccode%3EPx%3C%2Fcode%3E%20to%20%3Ccode%3ERem%3C%2Fcode%3E)

第二步，运行时动态调整`rem`，可参考如下代码：

```javascript
(function (window, document) {

  function resize(){
    var ww = window.innerWidth;
    if (ww > window.screen.width) {
      window.requestAnimationFrame(resize);
    }
    else {
      if (ww > 750) ww = 750;
      // 下面代码按照比例为100px = 1rem，此处一定要同pxToRem的转换比例
      document.documentElement.style.fontSize = ww * 100 / 750 + 'px';
    }
  }

  if (document.readyState !== 'loading') {
    resize();
  } else {
    document.addEventListener('DOMContentLoaded', resize);
  }

  window.addEventListener('resize', resize);

})(window, document);
```

也可使用官方提供的脚手架模板[mand-mobile-template](https://github.com/mand-mobile/mand-mobile-template)快速初始化新项目，内部已集成以上所有相关配置。


##### vh/vw

对于一些不太考虑兼容的场景，可直接引入产出包中的`lib-vw`中的代码，样式单位为`vh/vw`，参考[产出包](https://didi.github.io/mand-mobile/#/zh-CN/docs/started?anchor=%E4%BA%A7%E5%87%BA%E5%8C%85%E7%9B%AE%E5%BD%95)中的`lib-vw`中的代码，样式单位为`vh/vw`。

#### 为什么组件没有样式？

首先要确定组件的引入方式，全量引入或者按需引入，很多此类问题的出现往往是因为按需加载配置有误而没有生效导致了组件全量引入。

对于按需引入，组件会自动的加载依赖，但是对于全量引入需手动引入样式，参考[引入方式](https://didi.github.io/mand-mobile/#/zh-CN/docs/started?anchor=%E5%BC%95%E5%85%A5)。


#### 为什么组件主题定制没有生效？

主题定制方案基于`stylus`，因为请务必确保引入的是`components`内的源码，参考[产出包](https://didi.github.io/mand-mobile/#/zh-CN/docs/started?anchor=%E4%BA%A7%E5%87%BA%E5%8C%85%E7%9B%AE%E5%BD%95)。

#### 为什么配置了`postcss-pxtorem`后，页面除了`mand-mobile`组件以外的其他部分变小了？（postcss-pxtorem的配置问题）

`mand-mobile`组件(750px, 2x)与页面或者其他第三方组件库(375px, 1x)的基准不一致，故`postcss-pxtorem`的`rootVaule`需要设置不同的值，因此这种情况下不能再`.postcssrc.js`中统一设置，而需要在[Webpack Rules](https://www.webpackjs.com/configuration/module/#module-rules)中针对特定的目录进行特定的配置。可参考[issue#103](https://github.com/didi/mand-mobile/issues/103)