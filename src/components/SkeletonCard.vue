<template>
  <div class="skeleton-card" aria-hidden="true">
    <div class="block poster"></div>
    <div class="block title"></div>
    <div class="block meta"></div>
  </div>
</template>

<style scoped lang="scss">
@keyframes shimmer {
  from {
    background-position: 100% 0;
  }
  to {
    background-position: -100% 0;
  }
}

.block {
  border-radius: $radius-sm;
  background: linear-gradient(90deg, $bg-secondary 0%, $bg-elevated 50%, $bg-secondary 100%);
  background-size: 200% 100%;
  animation: shimmer 1.4s linear infinite;
}

.poster {
  aspect-ratio: 2 / 3;
  border-radius: $radius-md;
}

.title {
  height: 14px;
  width: 80%;
  margin-top: 14px;
}

.meta {
  height: 12px;
  width: 40%;
  margin-top: 8px;
}
</style>
