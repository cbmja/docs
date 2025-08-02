<template>
  <didv>
    <el-dialog title="Shipping address" :visible.sync="dialogFormVisible" >
      {{ id }} <!-- 아이디를 출력 -->
    </el-dialog>
  </didv>
</template>

<script>
export default {
  name: 'Dialog',
  props: {
    dialogFormVisible: Boolean,
    id: String // 부모로부터 전달받은 id
  },
  data() {
    return {
      // eslint-disable-next-line vue/no-dupe-keys
      dialogFormVisible: false // 초기 상태는 false로 설정, 부모로부터 관리됨
    }
  }
}
</script>
