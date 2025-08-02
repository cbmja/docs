<template>
  <div class="upload-container">
    <el-upload
      v-if="fileName === 'please upload file'"
      :data="dataObj"
      :multiple="false"
      :show-file-list="false"
      :on-success="handleUploadSuccess"
      :on-change="handleFileChange"
      class="file-uploader"
      drag
      action="https://httpbin.org/post"
    >
      <i class="el-icon-upload" />
      <div class="el-upload__text">
        allowed types: <em> hwp</em>
      </div>
    </el-upload>

    <div v-if="fileName !== 'please upload file'" class="el-upload__text">
      <el-button icon="el-icon-refresh" type="danger" @click="handleRefreshFile">
        파일 변경
      </el-button>
      <el-button icon="el-icon-s-promotion" type="primary">
        업로드
      </el-button>
    </div>
    <p>파일명: <em style="color: blue;">{{ fileName }}</em></p>
  </div>
</template>

<script>
import { getToken } from '@/api/qiniu'

export default {
  name: 'UploadFile',
  props: {
    value: {
      type: String,
      default: ''
    }
  },
  data() {
    return {
      tempUrl: '',
      dataObj: { token: '', key: '' },
      fileName: 'please upload file'
    }
  },
  computed: {
    imageUrl() {
      return this.value
    }
  },
  methods: {
    emitInput(val) {
      this.$emit('input', val)
    },
    handleFileChange(file, fileList) {
      // 파일이 선택될 때마다 파일명 업데이트
      this.fileName = file.name
      console.log('dasfasd')
      console.log(this.fileName)
    },
    handleRefreshFile() {
      this.fileName = 'please upload file'
    },
    handleUploadSuccess(file) {
      this.emitInput(file.files.file)
    },
    beforeUpload() {
      const _self = this
      return new Promise((resolve, reject) => {
        getToken().then(response => {
          const key = response.data.qiniu_key
          const token = response.data.qiniu_token
          _self._data.dataObj.token = token
          _self._data.dataObj.key = key
          this.tempUrl = response.data.qiniu_url
          resolve(true)
        }).catch(err => {
          console.log(err)
          reject(false)
        })
      })
    }
  }
}
</script>

<style lang="scss" scoped>
@import "~@/styles/mixin.scss";
.upload-container {
  width: 100%;
  position: relative;
  @include clearfix;
  .file-uploader {
    width: 100%;
    float: none;
  }
  .image-preview {
    width: 200px;
    height: 200px;
    position: relative;
    border: 1px dashed #d9d9d9;
    float: left;
    margin-left: 50px;
    .image-preview-wrapper {
      position: relative;
      width: 100%;
      height: 100%;
      img {
        width: 100%;
        height: 100%;
      }
    }
    .image-preview-action {
      position: absolute;
      width: 100%;
      height: 100%;
      left: 0;
      top: 0;
      cursor: default;
      text-align: center;
      color: #fff;
      opacity: 0;
      font-size: 20px;
      background-color: rgba(0, 0, 0, .5);
      transition: opacity .3s;
      cursor: pointer;
      text-align: center;
      line-height: 200px;
      .el-icon-delete {
        font-size: 36px;
      }
    }
    &:hover {
      .image-preview-action {
        opacity: 1;
      }
    }
  }
  .image-app-preview {
    width: 320px;
    height: 180px;
    position: relative;
    border: 1px dashed #d9d9d9;
    float: left;
    margin-left: 50px;
    .app-fake-conver {
      height: 44px;
      position: absolute;
      width: 100%; // background: rgba(0, 0, 0, .1);
      text-align: center;
      line-height: 64px;
      color: #fff;
    }
  }
}
</style>
