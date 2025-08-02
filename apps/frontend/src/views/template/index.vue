<template>
  <div class="app-container documentation-container">
<!--  sss template file upload sss  -->
    <el-upload
      ref="upload"
      class="upload-demo"
      action="https://jsonplaceholder.typicode.com/posts/"
      :auto-upload="false"
      :on-change="handleCheckFile"
      :multiple="true"
    >
    <el-button slot="trigger" size="small" type="primary">문서 선택</el-button>
    <el-button style="margin-left: 10px;" size="small" type="success" @click="submitUpload">양식 저장</el-button>
      <div class="el-upload__tip" slot="tip">allowed file types: <em style="color: blue;">hwp</em> </div>
    </el-upload>
<!--  eee template file upload eee  -->

<!--  sss template file list sss  -->
    <TemplateCard :list="list" />
<!--  eee template file list eee  -->
  </div>
</template>

<script>
import TemplateCard from '@/components/Template/TemplateCard.vue'

export default {
  name: 'TemplateIndexComp',
  components: { TemplateCard },
  data() {
    return {
      list: [
        { id: '1', title: 'Document 1', desc: 'Description for Document 1' },
        { id: '2', title: 'Document 2', desc: 'Description for Document 2' },
        { id: '3', title: 'Document 3', desc: 'Description for Document 3' }
      ]
    }
  },
  methods: {
    handleCheckFile(file) { // 파일 선택시 유효성 검사
      const fileExtension = file.name.split('.').pop().toLowerCase()
      // 확장자 검사 (hwp 파일만 허용)
      if (file && fileExtension !== 'hwp') {
        this.$message({
          message: '현재는 hwp 파일만 지원중입니다.',
          type: 'error'
        })
        this.$refs.upload.handleRemove(file)
        return false
      }
      // 파일 크기 검사 (2000KB 이하만 허용)
      const isLt2MB = file.size / 1024 / 1024 < 2
      if (!isLt2MB) {
        this.$message({
          message: '1회 최대 업로드 가능 용량: 2000KB',
          type: 'error'
        })
        this.$refs.upload.handleRemove(file)
        return false
      }
      return true
    },
    submitUpload() { // 파일 업로드 처리
      this.$refs.upload.submit()
      console.log('upload')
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
