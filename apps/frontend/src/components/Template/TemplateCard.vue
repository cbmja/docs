<template>
<!--  sss upload template list sss  -->
  <div class="template-card-container">
    <div v-for="(item, index) in list" :key="index" class="template-card-element" @click="handleSelectTemplate(item.id)">
      <p>{{ item.title }}</p>
    </div>
  </div>
<!--  eee upload template list eee  -->
</template>

<script>
export default {
  props: {
    list: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      loading: false,
      excelData: {
        header: null,
        results: null
      }
    }
  },
  methods: {
    handleSelectTemplate(templateId) {
      console.log(templateId)
    }
  }
}
</script>

<style scoped>
.template-card-container {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  width: 100%;
  margin-top: 20px;
}

.template-card-element {
  border: 2px solid #bbb;
  width: 100%;
  height: 90px;
  margin: 10px 0 0 0;
  font-size: 24px;
  border-radius: 5px;
}
</style>
