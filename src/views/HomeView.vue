<script setup lang="ts">
import TheWelcome from '../components/TheWelcome.vue'
</script>

<template>
  <main>
    <el-button type="primary">Primary</el-button>
    <div class="el-row w-150px mb-2" style="">
      <!-- 查看 Computed 面板，确认：
        width: 150px 来自哪个样式表
        margin-bottom: 0.5rem 来自哪个样式表
      -->
      111
    </div>
    <TheWelcome />
  </main>
</template>
