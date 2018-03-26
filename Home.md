## Mand Mobile —— 基于金融场景的Vue组件库

*Mand Mobile*是由滴滴的金融业务前端团队基于`Vue.js`开发的，面向金融场景的移动端组件库。它遵循统一的视觉设计规范，由包括基础、表单、操作反馈和业务在内的四类组件组成。Mand Mobile致力于提升金融类产品的用户体验，提高设计和研发效率，让复杂的金融场景变得简单。

### 为什么

金融类产品种类繁多，功能相比一般项目更为复杂，设计及开发成本较高。从各种表单的填写，验证码/密码输入，到图表展示，再到数字键盘和收银台。这些功能往往使用频率较高，对于视觉一致性和兼容性都有着更高的要求。

在这个背景下，我们尝试在项目的设计和开发过程中积累了一些高频使用的组件，逐渐梳理出统一的视觉和开发规范，以期望能够帮助团队快速地迭代出各类金融产品。经过一年时间的积累，组件库已应用于滴滴金融四大业务板块（保险、理财、信贷、支付）共10余款产品中（*保险平台*，*小桔医保*，*金桔宝*，*滴水贷*，*自助理赔系统*等），并在业务的考验中不断成熟。与此同时，我们也在不断完善组件库的使用体验，并尝试将视觉和逻辑抽离，从而使其能够覆盖更多的金融场景。
	

### 有什么

#### 丰富的组件

Mand Mobile提供了30个以上的实用组件，能够满足一般移动端页面开发中的大部分常见需求。其中的业务类组件还针对金融场景，提取了包括图表、数字键盘等在内的金融类产品特有的常用组件，从而更好地满足金融类产品的开发需要。

![mand-mobile-components](http://static.galileo.xiaojukeji.com/static/tms/other/mand-components.jpg)

#### 统一的视觉规范

金融产品的视觉设计既要兼顾解决问题的可用性，又要具备信息传达的直观度和界面展现的美观度。为了达成这一目标，Mand Mobile的视觉设计规范划分为功能型组件规范和非功能性视觉规范两部分。功能型组件包括但不限于浮层，提示，弹窗，表单等，强调平台化的统一复用和对接研发的高效率实现。非功能性视觉规范会定义主辅颜色体系，场景按钮等，强调金融与公司场景产品的合理融合，以及各分支产品线视觉体验上的统一。

Mand Mobile的视觉规范由滴滴的金融业务团队的专业设计师专门设计并维护，保证了应用的项目内部、项目之间都能保持高度的视觉一致性。它简洁大气的设计风格，在保证项目整体的美观与格调的同时，也让其有能力适应更广泛的应用场景。

#### 详细的文档和示例

我们为每个组件编写了详细的说明文档，从组件的引入方法，到属性`Props`，事件`Events`，公共方法`Methods`等都有详细的介绍。为了更直观的介绍组件使用方法以及效果，我们针对每个组件都提供了多个可以即时操作的demo，从而让用户能更直观地了解组件的各项功能。

##### Chart Demo
![mand-chart-demo](http://static.galileo.xiaojukeji.com/static/tms/other/mand-chart-demo.jpg)

##### Chart API
![mand-chart-api](http://static.galileo.xiaojukeji.com/static/tms/other/mand-chart-api.jpg)

#### 严格控制的Bundle体积

在保证功能完善、强大的同时，Mand Mobile还在Bundle体积上表现出色。Mand Mobile可导出`es`，`umd`两种格式包，其中`es`打包大小仅为139kb(gzip 34kb)，`umd`格式最终大小仅为135kb(gzip 33kb)，从而为使用者在控制项目体积上提供有力的帮助。

除此之外，Mand Mobile还支持`tree shaking`以及支持按需加载，对于仅需使用部分组件的项目来说，这能进一步减小项目的体积。具体的配置方法可参考快速上手中的引用部分。


#### 灵活转换的样式主题

* 样式主题
	
  尽管Mand Mobile的设计风格简约优雅，足以适应大部分项目的视觉要求，但您仍可为其定制专属的样式主题。Mand Mobile内部样式基于[`Stylus`](http://stylus-lang.com/)开发，可通过全局和组件的样式变量对主题样式进行调整。
  
  ![mand-mobile-theme.jpg](http://static.galileo.xiaojukeji.com/static/tms/other/mand-theme.jpg)


### 怎么用

* 安装

```
npm install mand-mobile --save
```

* 引入 

```javascript
import Vue from 'vue'
import mandMobile from '@didi/mand-mobile'

Vue.use(mandMobile)
```

* 使用

```
<template>
  <div id="app">
    <md-field title="投保人" class="block">
      <md-input-item
        title="投保人姓名"
        placeholder="请填写投保人姓名"
      ></md-input-item>
      <md-input-item
        title="身份证号"
        placeholder="请填写投保人身份证号"
      ></md-input-item>
    </md-field>
    <md-field title="被保人" class="block">
      <md-input-item
        title="被保人姓名"
        placeholder="请填写被保人姓名"
      ></md-input-item>
      <md-field-item
        title="与投保人关系"
        arrow="arrow-right"
        :value="relation"
        @click="isPickerShow = true"
        solid
      ></md-field-item>
      <md-picker
        v-model="isPickerShow"
        :data="pickerData"
        title="选择与投保人关系"
      ></md-picker>
      <md-input-item
        title="身份证号"
        placeholder="请填写被保人身份证号"
      ></md-input-item>
      <md-input-item
        title="手机号"
        type="phone"
        placeholder="请填写被保人手机号"
      ></md-input-item>
    </md-field>
    <md-agree class="agree">
      本人承诺投保人已充分了解本保险产品，并保证投保信息的真实性，理解并同意
    </md-agree>
    <md-action-bar :actions="actionBarData">
      &yen;128.00
    </md-action-bar>
  </div>
</template>

<script>
import {
  Agree,
  ActionBar,
  Field,
  FieldItem,
  InputItem,
  Picker
} from '@didi/mand-mobile'

export default {
  name: 'app',

  components: {
    [Agree.name]: Agree,
    [ActionBar.name]: ActionBar,
    [Field.name]: Field,
    [FieldItem.name]: FieldItem,
    [InputItem.name]: InputItem,
    [Picker.name]: Picker
  },

  data () {
    return {
      relation: '本人',
      isPickerShow: false,
      actionBarData: [{
        text: '我要投保'
      }],
      pickerData: [[{text:'本人'},{text:'父母'},{text:'配偶'},{text:'子女'}]]
    }
  }
}
</script>
```

得到页面如下所示：   

![mand-actual-demo.jpg](http://static.galileo.xiaojukeji.com/static/tms/other/mand-actual-demo.jpg)

### 接下来

Mand Mobile刚刚起步不久，目前仍存在一些不够完善的地方。在继续完善现有组件的同时，我们还会继续积累更多的实用组件，另外也会尝试将视觉和逻辑抽离，从而来满足更多更广泛的使用需求。

我们衷心地期望Mand Mobile的出现能够对您的工作有所帮助。与此同时，我们也期望得到您的支持、反馈和参与，为让金融业务开发更简单的目标而共同努力。您遇到的任何问题，可随时在[GitHub]()提交。

### 链接

Home:  [didi.github.io/mand-mobile]()   
Github:  [github.com/didi/mand-mobile]()   
Examples:  [github.com/didi/mand-mobile]()   

