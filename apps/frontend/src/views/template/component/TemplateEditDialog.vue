<template>
  <el-dialog
    title="템플릿 양식 생성"
    :visible.sync="dialogFormVisible"
    width="98%"
    :before-close="handleCloseDialog"
    ref="dialog"
    :top="top"
  >
    <div style="min-height: 70vh;">
      {{ id }} <!-- 아이디를 출력 -->
    </div>

  </el-dialog>
</template>

<script>
export default {
  name: 'TemplateEditDialog',
  props: {
    dialogFormVisible: {
      type: Boolean,
      required: true
    },
    id: {
      type: String,
      required: true
    }
  },
  data() {
    return {
      top: '2%'
    }
  },
  methods: {
    handleCloseDialog(done) {
      // $confirm로 확인 메시지 띄우기
      this.$confirm('저장하지 않은 작업은 저장되지 않습니다. 정말 나가시겠습니까?', 'Warning', {
        confirmButtonText: 'OK',
        cancelButtonText: 'Cancel',
        type: 'warning'
      })
        .then(() => {
          // OK 버튼 클릭 시 다이얼로그 닫기
          this.$emit('update:dialogFormVisible', false)// 부모에게 상태 변경을 알림
          done()
          this.$message({
            type: 'warning',
            message: '작업 나가기'
          })
        })
        .catch(() => {
          this.$message({
            type: 'info',
            message: '작업 계속'
          })
        })
    }
  }
}
</script>
