<script setup lang="ts">
import { ref } from "vue";

const src = ref("");
const sizes = ref({
  width: 0,
  height: 0,
});
const coords = ref({
  x: 0,
  y: 0,
});

const isBlockVisible = ref(false);

const handleMouseDown = (event: MouseEvent) => {
  coords.value = {
    x: event.offsetX,
    y: event.offsetY,
  };
  isBlockVisible.value = false;
};

const handleMouseUp = (event: MouseEvent) => {
  isBlockVisible.value = true;
  sizes.value = {
    width: Math.abs(coords.value.x - event.offsetX),
    height: Math.abs(coords.value.y - event.offsetY),
  };
};

const handleUpload = (event: Event) => {
  const target = event.target as HTMLInputElement;

  if (target.files && target.files[0]) {
    src.value = URL.createObjectURL(target.files[0]);
  }
};
</script>

<template>
  <div :class="$style.root">
    <input type="file" @change="handleUpload" />
    <div
      :class="$style.container"
      @mousedown="handleMouseDown"
      @mouseup="handleMouseUp"
    >
      <div
        v-if="isBlockVisible"
        :class="$style.block"
        :style="{
          width: `${sizes.width}px`,
          height: `${sizes.height}px`,
          top: `${coords.y}px`,
          left: `${coords.x}px`,
        }"
      >
        <div :class="[$style.blockItem, $style.topLeft]"></div>
        <div :class="[$style.blockItem, $style.topRight]"></div>
        <div :class="[$style.blockItem, $style.bottomLeft]"></div>
        <div :class="[$style.blockItem, $style.bottomRight]"></div>
      </div>
      <img draggable="false" :class="$style.img" :src="src" />
    </div>
    <button type="button" @click="console.log(coords)">Save</button>
  </div>
</template>

<style module>
.root {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}

.container {
  position: relative;
  display: flex;
  width: 800px;
  height: 400px;
  border: 1px solid #000;
  user-select: none;
}

.block {
  position: absolute;
  display: flex;
  border: 1px solid cyan;
  pointer-events: none;
}

.blockItem {
  position: absolute;
  width: 20px;
  height: 20px;
  background: cyan;

  &.topLeft {
    top: -10px;
    left: -10px;
  }

  &.topRight {
    top: -10px;
    right: -10px;
  }

  &.bottomLeft {
    bottom: -10px;
    left: -10px;
  }

  &.bottomRight {
    bottom: -10px;
    right: -10px;
  }
}

.img {
  width: 100%;
  height: auto;
  object-fit: contain;
}
</style>
