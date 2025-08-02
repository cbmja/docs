<template>
  <el-dialog
    title="템플릿 양식 생성"
    :visible.sync="dialogFormVisible"
    width="95%"
    :before-close="handleCloseDialog"
    ref="dialog"
  >
    {{ id }} <!-- 아이디를 출력 -->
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
  methods: {
    handleCloseDialog(done) {
      const isConfirmed = confirm('저장하지 않은 작업은 저장되지 않습니다. 정말 나가시겠습니까?')
      if (isConfirmed) {
        this.$emit('update:dialogFormVisible', false) // 부모에게 상태 변경을 알림
        done() // 다이얼로그 닫기
      }
    }
  }
}
</script>
