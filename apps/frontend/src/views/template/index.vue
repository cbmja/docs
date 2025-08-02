<template>
  <div class="app-container documentation-container">
    <el-upload
      ref="upload"
      class="upload-demo"
      action="https://jsonplaceholder.typicode.com/posts/"
      :auto-upload="false">
      <el-button slot="trigger" size="small" type="primary">문서 선택</el-button>
      <el-button style="margin-left: 10px;" size="small" type="success" @click="submitUpload">양식 저장</el-button>
      <div class="el-upload__tip" slot="tip">jpg/png files with a size less than 500kb</div>
    </el-upload>
    <TemplateCard :list="list" />
  </div>
</template>

<script>
import TemplateCard from '@/components/Template/TemplateCard.vue'

export default {
  name: 'UploadExcel',
  components: { TemplateCard },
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
    submitUpload() {
      this.$refs.upload.submit()
      console.log('upload')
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
