<template>
  <div class="app-container documentation-container">
    <UploadFile />
    <TemplateCard :list="list" />
  </div>
</template>

<script>
import UploadFile from '@/components/Upload/UploadFile.vue'
import TemplateCard from '@/components/Template/TemplateCard.vue'

export default {
  name: 'UploadExcel',
  components: { TemplateCard, UploadFile },
  data() {
    return {
      list: [
        { title: 'Document 1', desc: 'Description for Document 1' },
        { title: 'Document 2', desc: 'Description for Document 2' },
        { title: 'Document 3', desc: 'Description for Document 3' }
      ]
    }
  },
  methods: {
    beforeUpload(file) {
      const isLt1M = file.size / 1024 / 1024 < 1
      if (isLt1M) {
        return true
      }

      this.$message({
        message: 'Please do not upload files larger than 1MB in size.',
        type: 'warning'
      })
      return false
    },
    handleSuccess({ results, header }) {
      this.tableData = results
      this.tableHeader = header
    }
  }
}
</script>

<style lang="scss" scoped>
.documentation-container {
  margin: 50px;
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-start;
}
</style>
