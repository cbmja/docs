<template>
  <el-dialog title="템플릿 양식 생성" :visible.sync="dialogFormVisible" width="95%" :before-close="handleCloseDialog" ref="dialog">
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
    handleCloseDialog() {
      if (confirm('저장하지 않은 작업은 저장되지 않습니다. 정말 나가시겠습니까?')) {
        props.dialogFormVisible = false
      }
    }
  }
}
</script>
