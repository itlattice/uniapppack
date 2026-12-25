<template>
<div class="packwindow position-fixed" v-if="show">
  <div class="mask" @click="closeWindow"></div>
  <div class="window" ref="containerRef">
    <div class="line" v-for="(item,index) in messages" :key="`${index}-${item.content}`" :style="{color:item.color||'white'}">{{item.content}}</div>
  </div>

</div>
<div v-if="packResult" class="pack-result" :class="packResult.success ? 'success' : 'failure'" role="status">
  <span>{{ packResult.success ? '打包成功' : '打包失败' }}</span>
  <button v-if="packResult.path" type="button" class="result-link" @click="openResultPath">
    {{ packResult.success ? '打开' : packResult.path }}
  </button>
  <span v-else>{{ packResult.detail }}</span>
  <button type="button" class="result-close" aria-label="关闭提示" @click="packResult = null">×</button>
</div>
</template>
<script setup>
import { ref, watch, nextTick, onMounted,defineProps } from 'vue'
import {$getCurrentTime} from "@/common/common";
import {$packAndroidAppUniappx, $packIosAppUniappx, $packAndroidAppUniapp, $packIosAppUniapp} from "@/common/pack";
import {$pushPackLog} from "@/common/file";

const containerRef = ref(null)
const { ipcRenderer } = window.require('electron')
const path = window.require('path')
const packResult = ref(null)
let currentLogs = []
let packing = false
let closeTimer = null

const openResultPath = async () => {
  try {
    await ipcRenderer.invoke('open-pack-result-path', packResult.value.path)
  } catch (error) {
    packResult.value = { ...packResult.value, path: '', detail: `打开失败：${error.message}` }
  }
}

const props=defineProps({
  show:{
    type:Boolean,
    default:false
  },
  config:{
    type:Object,
    default:()=>({})
  }
})

const emit=defineEmits(['update:show','close'])

const messages=ref([])

const closeWindow=()=>{
  emit('update:show',false)
  emit('close')
}

const scrollToBottom = () => {
  if (containerRef.value) {
    containerRef.value.scrollTop = containerRef.value.scrollHeight
  }
}

// 监听消息变化，自动滚动到底部
watch(messages, async () => {
  await nextTick()
  scrollToBottom()
}, { deep: true })

let messageIndex=0;
watch(()=>props.show,()=>{
  if(props.show){
    scrollToBottom()
    // var index=0;
    // messageIndex=setInterval(()=>{
    //   messages.value.push('aaaa'+index);
    //   index++;
    //   console.log(props.config)
    // },1000)
  } else{
    messages.value=[];
    clearInterval(messageIndex)
  }
})

const pushLog=(log,color='white')=>{
  var time=$getCurrentTime();
  var contennt=time+" "+log;
  messages.value.push({content:contennt,color:color})
  currentLogs.push(contennt)
  $pushPackLog(contennt + '\n').catch((error) => console.error('写入历史打包日志失败：', error))
}

const startPack=async ()=>{
  if (packing) return
  packing = true
  clearTimeout(closeTimer)
  currentLogs = []
  packResult.value = null
  console.log('开始打包',props.config)
  pushLog("开始打包"+ JSON.stringify(props.config))
  pushLog("检查配置中...")
  try {
    const currentPlatform = props.config?.packPlatform || (props.config?.ios ? 'ios' : 'android');
    const currentAppType = props.config?.appType || 'uniappx'; // 默认 uniappx

    let result;
    if (currentPlatform === 'ios') {
      // iOS 平台，根据 appType 分发
      if (currentAppType === 'uniapp') {
        result = await $packIosAppUniapp(props.config, pushLog);
      } else {
        result = await $packIosAppUniappx(props.config, pushLog);
      }
    } else {
      // Android 平台，根据 appType 分发
      if (currentAppType === 'uniapp') {
        result = await $packAndroidAppUniapp(props.config, pushLog);
      } else {
        result = await $packAndroidAppUniappx(props.config, pushLog);
      }
    }

    if (!result) throw new Error('打包前检查未通过，请查看日志')
    const outputPath = currentPlatform === 'ios'
      ? result.projectDir || result.openedPath
      : result.debugProjectApkPath || result.targetApkPath
    if (!outputPath) throw new Error('打包未返回产物路径，请查看日志')

    if (result?.projectDir) {
      pushLog(`原生工程目录：${result.projectDir}`,'#67c23a')
    }
    if (result?.workspacePath) {
      pushLog(`Xcode 工作区：${result.workspacePath}`,'#67c23a')
    }
    if (result?.openedPath) {
      pushLog(`已打开目录：${result.openedPath}`,'#67c23a')
    }
    if (result?.targetApkPath) {
      pushLog(`临时目录 APK：${result.targetApkPath}`,'#67c23a')
    }
    if (result?.debugProjectApkPath) {
      pushLog(`项目调试 APK：${result.debugProjectApkPath}`,'#67c23a')
    }
    pushLog("打包完成，即将关闭",'#67c23a')
    try {
      await ipcRenderer.invoke('save-pack-result-log', currentLogs.join('\n') + '\n')
    } catch (logError) {
      console.error('保存本次打包日志失败：', logError)
    }
    packResult.value = { success: true, path: currentPlatform === 'ios' ? outputPath : path.dirname(outputPath) }
    closeTimer = setTimeout(() => closeWindow(), 5000)
  } catch (error) {
    pushLog(error?.message || '打包失败','#f56c6c')
    try {
      const logPath = await ipcRenderer.invoke('save-pack-result-log', currentLogs.join('\n') + '\n')
      packResult.value = { success: false, path: logPath }
    } catch (logError) {
      packResult.value = { success: false, path: '', detail: `日志保存失败：${logError.message}` }
    }
  } finally {
    packing = false
  }
}

defineExpose({
  startPack
})

</script>

<style scoped lang="less">
.pack-result {
  position: fixed;
  right: 20px;
  bottom: 35px;
  z-index: 1001;
  display: flex;
  align-items: center;
  gap: 8px;
  max-width: min(600px, calc(100vw - 40px));
  padding: 12px 16px;
  background: #fff;
  border: 1px solid currentColor;
  border-radius: 6px;
  box-shadow: 0 2px 12px #0002;
  &.success { color: #38952a; }
  &.failure { color: #d33d3d; }
  .result-link {
    color: inherit;
    min-width: 0;
    overflow-wrap: anywhere;
    text-align: left;
    text-decoration: underline;
    cursor: pointer;
    background: none;
    border: 0;
    padding: 0;
  }
  .result-close {
    color: inherit;
    cursor: pointer;
    background: none;
    border: 0;
    font-size: 20px;
    line-height: 1;
  }
}
.packwindow {
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 999;
  .mask{
    position: absolute;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    background: #00000099;
  }
  .window{
    background: black;
    color: #e8e8e8;
    padding: 10px;
    position: fixed;
    overflow-x: hidden;
    overflow-y: scroll;
    scrollbar-width: none; /* Firefox */
    -ms-overflow-style: none; /* IE/Edge */
    width: 500px;
    height: 300px;
    left: 200px;
    top: 130px;
    border-radius: 10px;
    box-shadow: 1px 2px 9px #353535;
  }
  .window::-webkit-scrollbar {
    display: none;
  }
}
</style>