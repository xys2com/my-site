<!--
  * @description:
  * @Author: xuyushu
  * @Date: 2025-12-03 14:13:08
  * @LastEditors: xuyushu
-->
<template>
  <div v-if="show" class="curriculum-vitae" @click="show = false">
    <div
      class="warp"
      :style="`width:${$Width + 10}px;height:${$Height}px`"
      @click.stop
    >
      <div class="page-container">
        <div class="page" :style="$PageStyle">
          <div class="content">
            <div class="name">简历</div>
            <div class="title">基本信息</div>
            <div class="item">
              <div class="label">姓名</div>
              <div class="text-val">徐钰舒|男</div>
            </div>
            <div class="item">
              <div class="label">学历</div>
              <div class="text-val">统考专科|衔接本科</div>
            </div>
            <div class="item">
              <div class="label">联系方式</div>
              <div class="text-val">
                <el-popover
                  title="微信（同电话号码）"
                  width="324"
                  placement="bottom"
                >
                  <template #reference>
                    <span>13637717754</span>
                  </template>
                  <template #default>
                    <img
                      src="@/assets/imgs/wx-qrcode.jpg"
                      alt=""
                      class="qrcode"
                    />
                  </template>
                </el-popover>
                <el-popover
                  title="邮箱（同qq号）"
                  width="324"
                  placement="bottom"
                >
                  <template #reference>
                    <span>369662247@qq.com</span>
                  </template>
                  <template #default>
                    <img
                      src="@/assets/imgs/qq-qrcode.jpg"
                      alt=""
                      class="qrcode"
                    />
                  </template>
                </el-popover>
              </div>
            </div>
            <div class="item">
              <div class="label">工作经验</div>
              <div class="text-val">8年</div>
            </div>
            <div class="item">
              <div class="label">期望薪资</div>
              <div class="text-val">12-15k</div>
            </div>
            <div class="item">
              <div class="label">Github</div>
              <div class="text-val">
                <a href="https://github.com/xys2com" target="_blank"
                  >https://github.com/xys2com
                </a>
              </div>
            </div>
            <div class="title">个人简介</div>
            <p class="item-p" v-for="iitem in $info">{{ iitem }}</p>
            <div class="title">最近工作简述</div>
            <template v-for="witem in $workDesc">
              <div class="item item-t">
                {{ witem.name }}
              </div>
              <p class="item-p" v-for="item in witem.content">{{ item }}</p>
            </template>
            <div class="title">工作经历</div>
            <p class="item-p" v-for="citem in $companys">{{ citem }}</p>
            <div class="title">最近项目</div>
            <template v-for="pitem in $project">
              <div class="item item-t">
                {{ pitem.name }}
              </div>
              <p class="item-p" v-for="item in pitem.content">{{ item }}</p>
            </template>
            <div class="title">日常学习</div>
            <p class="item-p" v-for="sitem in $studys">{{ sitem }}</p>
          </div>
        </div>
        <!-- <div class="page" :style="$PageStyle">
          <div class="content">
            <div class="name">内容</div>
          </div>
        </div> -->
      </div>
      <Horse />
    </div>
  </div>
</template>
<script lang="ts" setup>
import Horse from "./Horse.vue";
import { info, workDesc, companys, project, studys } from "./cvdata";
const $props = defineProps({
  modelValue: {
    type: Boolean,
    default: false,
  },
});
const $emit = defineEmits(["update:modelValue"]);
const show = computed({
  get() {
    return $props.modelValue;
  },
  set(v) {
    $emit("update:modelValue", v);
  },
});

const DPI = Math.round(window.devicePixelRatio * 96);
const UniMM = (DPI / 96) * 3.78; // 1mm 的像素

// a4纸宽度/高度
const $Width = UniMM * 210;
// const $Height = UniMM * 297;
const $Height = document.body.clientHeight - 80;
// a4 padding
const $PaddingVertical = 8 + 3 * UniMM;
const $PaddingAcross = 8 + 7 * UniMM;

const $PageStyle = computed(() => {
  return `min-height:${$Height}px;width:${$Width}px;padding:${$PaddingVertical}px ${$PaddingAcross}px`;
});

const $info = computed(() => {
  return info.split("\n");
});
const $companys = computed(() => {
  return companys.split("\n");
});
const $studys = computed(() => {
  return studys.split("\n");
});

const $workDesc = computed(() => {
  return workDesc.map((witem) => {
    return {
      name: witem.name,
      content: witem.content.split("\n"),
    };
  });
});
const $project = computed(() => {
  return project.map((witem) => {
    return {
      name: witem.name,
      content: witem.content.split("\n"),
    };
  });
});
</script>
<style lang="scss" scoped>
* {
  text-align: left;
}
.curriculum-vitae {
  height: 100vh;
  width: 100vw;
  background: #0003;
  left: 0;
  top: 0;
  position: fixed;
}
.warp {
  margin: 0px auto;
  margin-top: 40px;
  position: relative;
}
.page-container {
  overflow-y: auto;
  height: 100%;
  width: 100%;
  .page {
    position: relative;
    // margin-bottom: 20px;
    &:last-child {
      margin-bottom: 0;
    }
    .content {
      filter: url(#conform);
      color: #000;
      font-size: 20px;
      text-shadow: 0px 0px 2px #000a;
      .name {
        font-size: 32px;
        font-weight: bold;
        text-shadow: 0px 0px 3px #000a;
        text-align: center;
        transform: skewX(-2deg);
      }
      .title {
        font-size: 24px;
        font-weight: bold;
        text-indent: 28px;
        transform: skewX(-1deg);
        margin-bottom: 12px;
      }
      .item {
        display: flex;
        text-indent: 56px;
        margin-top: 6px;
        transform: skewX(-1deg);
        margin-bottom: 12px;
        line-height: 24px;
        & + .title {
          margin-top: 24px;
        }
        &.item-t {
          font-weight: bold;
          margin-top: 12px;
        }
      }
      .item-p {
        margin: 0;
        margin-bottom: 12px;
        text-indent: 28px;
        line-height: 24px;
        padding-left: 28px;
        transform: skewX(-1deg);
        & + .title {
          margin-top: 24px;
        }
      }
      .label {
        font-weight: bold;
        &::after {
          content: "：";
        }
      }
      .text-val {
        text-indent: 0;
        span,
        a {
          text-decoration: underline;
          transform: skewX(-6deg);
          display: inline-block;
          color: #000;
          cursor: pointer;
        }
        span + span {
          margin-left: 20px;
        }
      }
      .subitem {
      }
    }
    * {
      z-index: 9;
      position: relative;
    }
    &::before {
      content: "";
      display: block;
      width: 100%;
      height: 100%;
      filter: url("#roughpaper");
      background: #efeecb;
      z-index: 0;
      position: absolute;
      left: 0;
      top: 0;
    }
  }
}
.qrcode {
  width: 300px;
}
</style>
