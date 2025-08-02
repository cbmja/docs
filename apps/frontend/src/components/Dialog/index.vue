<template>
  <el-button type="text" @click="handleShowDialog">open a Form nested Dialog</el-button>
  <el-dialog title="Shipping address" :visible.sync="dialogFormVisible">
    {{id}}
  </el-dialog>
</template>
<script>
export default {
  props: {
    dialogFormVisible: Boolean,
    id: String
  },
  data() {
    return {

      dialogTableVisible: false,
      dialogFormVisible: false,
      form: {
        name: '',
        region: '',
        date1: '',
        date2: '',
        delivery: false,
        type: [],
        resource: '',
        desc: ''
      },
      formLabelWidth: '120px'
    };
  },methods{
    handleShowDialog(){
      dialogTableVisible = true;
    }
  }
};
</script>
