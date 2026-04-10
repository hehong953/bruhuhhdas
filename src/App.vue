<script setup>
import { ref } from 'vue'

let userName = ref('')
let photoUrl = ref('')
let userData = ref(null)

function 搜尋() {
  if (userName.value === '') {
    alert('請先輸入名字！')
    return
  }

  let apiUrl = 'https://api.github.com/users/' + userName.value

  fetch(apiUrl)
    .then(function(回應) {
      return 回應.json()
    })
    .then(function(資料) {
      photoUrl.value = 資料.avatar_url
      userData.value = 資料
    })
}
</script>

<template>
  <div class="page">
    <div class="header">
      <h1>GitHub 偵察機</h1>
      <p class="subtitle">輸入任何 GitHub 用戶名，快速查看用戶資訊</p>
    </div>

    <div class="search-box">
      <input 
        v-model="userName"  
        type="text" 
        placeholder="輸入 GitHub 用戶名（例：octocat）" 
        @keyup.enter="搜尋"
      />
      <button @click="搜尋">
        搜尋
      </button>
    </div>

    <div class="result" v-if="userData">
      <div class="avatar-section">
        <img :src="photoUrl" alt="用戶頭像" class="avatar" />
        <div class="avatar-info">
          <h2 class="name">{{ userData.name || userData.login }}</h2>
          <a :href="userData.html_url" target="_blank" class="username">@{{ userData.login }}</a>
        </div>
      </div>

      <div class="stats">
        <div class="stat-item">
          <span class="stat-number">{{ userData.followers }}</span>
          <span class="stat-label">追蹤者</span>
        </div>
        <div class="stat-item">
          <span class="stat-number">{{ userData.following }}</span>
          <span class="stat-label">追蹤中</span>
        </div>
        <div class="stat-item">
          <span class="stat-number">{{ userData.public_repos }}</span>
          <span class="stat-label">公開專案</span>
        </div>
      </div>

      <div class="bio" v-if="userData.bio">
        <p>{{ userData.bio }}</p>
      </div>

        <div class="location" v-if="userData.location">
        <span>{{ userData.location }}</span>
      </div>
    </div>

    <div class="empty-state" v-else>
      <div class="empty-icon"></div>
      <p>輸入用戶名稱開始搜尋</p>
    </div>
  </div>
</template>

<style scoped>
.page {
  background-color: #0d1117;
  min-height: 100vh;
  padding: 4rem 2rem;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.header {
  text-align: center;
  margin-bottom: 3rem;
}

h1 {
  color: #58a6ff;
  font-size: 2.5rem;
  margin: 0 0 0.5rem 0;
}

.subtitle {
  color: #8b949e;
  font-size: 1.1rem;
  margin: 0;
}

.search-box {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 3rem;
}

input {
  padding: 1rem 1.5rem;
  font-size: 1.1rem;
  border: 2px solid #30363d;
  border-radius: 10px;
  width: 350px;
  background-color: #161b22;
  color: #c9d1d9;
  transition: border-color 0.2s;
}

input::placeholder {
  color: #8b949e;
}

input:focus {
  outline: none;
  border-color: #58a6ff;
}

button {
  padding: 1rem 2rem;
  font-size: 1.1rem;
  font-weight: bold;
  background-color: #238636;
  color: white;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: background-color 0.2s;
}

button:hover {
  background-color: #2ea043;
}

.result {
  max-width: 700px;
  margin: 0 auto;
  background-color: #161b22;
  border-radius: 16px;
  padding: 2.5rem;
  border: 1px solid #30363d;
}

.avatar-section {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.avatar {
  width: 150px;
  height: 150px;
  border-radius: 50%;
  border: 4px solid #30363d;
}

.avatar-info {
  flex: 1;
}

.name {
  color: #f0f6fc;
  font-size: 2rem;
  margin: 0 0 0.5rem 0;
}

.username {
  color: #8b949e;
  font-size: 1.2rem;
  text-decoration: none;
}

.username:hover {
  color: #58a6ff;
  text-decoration: underline;
}

.stats {
  display: flex;
  gap: 2rem;
  padding: 1.5rem 0;
  border-top: 1px solid #30363d;
  border-bottom: 1px solid #30363d;
  margin-bottom: 1.5rem;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-number {
  color: #f0f6fc;
  font-size: 1.5rem;
  font-weight: bold;
}

.stat-label {
  color: #8b949e;
  font-size: 0.9rem;
}

.bio {
  color: #c9d1d9;
  font-size: 1rem;
  line-height: 1.6;
  margin-bottom: 1rem;
}

.location {
  color: #8b949e;
  font-size: 1rem;
}

.empty-state {
  text-align: center;
  padding: 4rem;
  color: #8b949e;
}

.empty-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
}
</style>
