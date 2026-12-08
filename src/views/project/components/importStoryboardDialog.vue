<template>
  <t-dialog
    v-model:visible="visible"
    header="按分镜 / 素材包导入"
    width="620px"
    :confirm-btn="{ content: '开始导入', loading }"
    @confirm="submit">
    <t-form label-align="top">
      <t-form-item label="素材包目录">
        <t-input v-model="form.folderPath" placeholder="粘贴素材包绝对路径，例如 C:\...\灵境视频分析_第1集" @blur="fillName" />
      </t-form-item>
      <t-form-item label="项目名称">
        <t-input v-model="form.name" placeholder="留空则使用素材包目录名" />
      </t-form-item>
      <t-form-item label="项目简介">
        <t-textarea v-model="form.intro" :autosize="{ minRows: 2, maxRows: 4 }" placeholder="留空则自动读取素材包说明" />
      </t-form-item>
      <div class="grid2">
        <t-form-item label="画面比例">
          <t-select v-model="form.videoRatio">
            <t-option value="16:9" label="16:9" />
            <t-option value="9:16" label="9:16" />
          </t-select>
        </t-form-item>
        <t-form-item label="图片质量">
          <t-select v-model="form.imageQuality">
            <t-option value="1K" label="1K" />
            <t-option value="2K" label="2K" />
            <t-option value="4K" label="4K" />
          </t-select>
        </t-form-item>
      </div>
      <t-form-item label="图片模型">
        <modelSelect v-model="form.imageModel" type="image" />
      </t-form-item>
      <t-form-item label="视频模型">
        <modelSelect v-model="form.videoModel" type="video" :changeConfig="true" @change="onVideoModelChange" />
      </t-form-item>
      <t-form-item label="画风">
        <t-input v-model="form.artStyle" placeholder="默认：无；可填国风、写实、电影感等" />
      </t-form-item>
    </t-form>
    <div class="tip">
      导入会创建项目、剧本、角色 / 场景 / 道具资产和 P01… 分镜；角色、场景、道具资产会自动带入素材包里的原片首帧作为参考图。
    </div>
  </t-dialog>
</template>

<script setup lang="ts">
import modelSelect from "@/components/modelSelect.vue";
import axios from "@/utils/axios";

const visible = defineModel<boolean>({ default: false });
const emit = defineEmits<{ success: [data: any] }>();

const loading = ref(false);
const form = ref({
  folderPath: "",
  name: "",
  intro: "",
  videoRatio: "16:9",
  imageQuality: "2K",
  imageModel: "",
  videoModel: "",
  artStyle: "无",
  mode: "singleImage",
});

function basename(value: string) {
  return value.replace(/[\\/]+$/, "").split(/[\\/]/).pop() || "";
}

function fillName() {
  if (!form.value.name && form.value.folderPath) form.value.name = basename(form.value.folderPath);
}

async function loadDefaultModels() {
  try {
    const [images, videos] = await Promise.all([
      axios.post("/modelSelect/getModelList", { type: "image" }),
      axios.post("/modelSelect/getModelList", { type: "video" }),
    ]);
    const firstImage = images.data?.[0];
    const firstVideo = videos.data?.[0];
    if (!form.value.imageModel && firstImage) form.value.imageModel = `${firstImage.id}:${firstImage.value}`;
    if (!form.value.videoModel && firstVideo) form.value.videoModel = `${firstVideo.id}:${firstVideo.value}`;
  } catch {
    // 模型列表为空时交给用户手动选择
  }
}

async function onVideoModelChange(value: string) {
  try {
    const { data } = await axios.post("/modelSelect/getModelDetail", { modelId: value });
    const modes = data?.mode;
    if (Array.isArray(modes) && modes.length) {
      const first = typeof modes[0] === "string" ? modes[0] : modes[0]?.value;
      if (first) form.value.mode = first;
    }
  } catch {
    // 保持默认 singleImage
  }
}

watch(visible, (open) => {
  if (open) loadDefaultModels();
});

async function submit() {
  fillName();
  if (!form.value.folderPath.trim()) return window.$message.warning("请填写素材包目录");
  if (!form.value.imageModel) return window.$message.warning("请选择图片模型");
  if (!form.value.videoModel) return window.$message.warning("请选择视频模型");

  loading.value = true;
  try {
    const { data } = await axios.post("/project/importStoryboard", {
      ...form.value,
      folderPath: form.value.folderPath.trim(),
    });
    window.$message.success(`导入完成：${data.assets} 个资产，${data.storyboards} 段分镜`);
    emit("success", data);
    visible.value = false;
  } catch (e: any) {
    window.$message.error(e?.message || "导入失败");
  } finally {
    loading.value = false;
  }
}
</script>

<style scoped lang="scss">
.grid2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}
.tip {
  margin-top: 4px;
  padding: 10px 12px;
  border-radius: 8px;
  background: var(--td-bg-color-container-hover);
  color: var(--td-text-color-secondary);
  font-size: 12px;
  line-height: 1.7;
}
</style>
