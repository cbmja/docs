<template>
  <div class="template-card-container">
    <!--  sss upload template list sss  -->
    <div v-for="(item, index) in list" :key="index" class="template-card-element" @click="handleSelectTemplate(item.id)">
      <p>{{ item.title }}</p>
    </div>
    <!--  eee edit dialog eee  -->
    <TemplateEditDialog :dialogFormVisible.sync="showModal" :id="templateId" />
    <!--  eee edit dialog  eee  -->
  </div>
</template>

<script>
import TemplateEditDialog from '@/views/template/component/TemplateEditDialog.vue';

export default {
  components: { TemplateEditDialog },
  props: {
    list: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      showModal: false, // 다이얼로그 상태 관리
      templateId: null// 선택된 템플릿 ID
    }
  },
  methods: {
    handleSelectTemplate(templateId) {
      this.showModal = true
      this.templateId = templateId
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
