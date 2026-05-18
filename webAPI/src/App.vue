<template>
  <div>
    <h1>郵便番号検索フォーム</h1>
    <p>郵便番号</p>
    <input
      type="text"
      v-model="zipcode">
    <button @click="zipSearch">
      検索
    </button>
    <p>住所</p>
    <input
      type="text"
      v-model="address">
    <p>カナ住所</p>
    <input
      type="text"
      v-model="kana">
  </div>
</template>

<script>
export default {
  data () {
    return {
      zipcode: '',
      address: '',
      kana: ''
    }
  },

  methods: {
    async zipSearch () {
      // zipcloud APIへアクセスし、HTTPレスポンス取得
      const response = await fetch(
        `https://zipcloud.ibsnet.co.jp/api/search?zipcode=${this.zipcode}`
      )
      // JSONをJavaScriptオブジェクトへ変換
      const data = await response.json()
      if (!data.results) {
        alert('住所が見つかりません')
      } else {
        this.address = this.createAddress(data.results[0])
        this.kana = this.createKana(data.results[0])
      }
    },

    createAddress (result) {
      return `${result.address1}${result.address2}${result.address3}`
    },

    createKana (result) {
      return `${result.kana1}${result.kana2}${result.kana3}`
    }
  }
}
</script>

<style>
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
