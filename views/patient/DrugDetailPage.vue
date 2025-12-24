<template>
  <ion-page>
    <ion-header class="custom-header">
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-back-button default-href="/rational-medication"></ion-back-button>
        </ion-buttons>
        <ion-title class="app-title">药品详情</ion-title>
      </ion-toolbar>
    </ion-header>
    
    <ion-content class="custom-content">
      <div class="container">
        <!-- 药品基本信息 -->
        <ion-card class="drug-info-card">
          <ion-card-content>
            <div class="drug-header">
              <div class="drug-icon">
                <ion-icon :icon="drugInfo.icon" class="drug-icon-img"></ion-icon>
              </div>
              <div class="drug-basic-info">
                <h2 class="drug-name">{{ drugInfo.name }}</h2>
                <p class="drug-category">{{ drugInfo.category }}</p>
                <p class="drug-type">{{ drugInfo.type }}</p>
              </div>
            </div>
          </ion-card-content>
        </ion-card>

        <!-- 药品详细信息 -->
        <ion-card class="drug-details-card">
          <ion-card-header>
            <ion-card-title class="card-title">药品信息</ion-card-title>
          </ion-card-header>
          <ion-card-content>
            <div class="detail-item">
              <span class="detail-label">通用名称：</span>
              <span class="detail-value">{{ drugInfo.genericName }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">商品名称：</span>
              <span class="detail-value">{{ drugInfo.brandName }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">主要成分：</span>
              <span class="detail-value">{{ drugInfo.ingredients }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">适应症：</span>
              <span class="detail-value">{{ drugInfo.indications }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">用法用量：</span>
              <span class="detail-value">{{ drugInfo.dosage }}</span>
            </div>
            <div class="detail-item">
              <span class="detail-label">注意事项：</span>
              <span class="detail-value">{{ drugInfo.precautions }}</span>
            </div>
          </ion-card-content>
        </ion-card>

        <!-- 用药指导 -->
        <ion-card class="medication-guide-card">
          <ion-card-header>
            <ion-card-title class="card-title">用药指导</ion-card-title>
          </ion-card-header>
          <ion-card-content>
            <div class="guide-section">
              <h4 class="guide-title">服用时间</h4>
              <p class="guide-content">{{ drugInfo.timing }}</p>
            </div>
            <div class="guide-section">
              <h4 class="guide-title">服用方法</h4>
              <p class="guide-content">{{ drugInfo.method }}</p>
            </div>
            <div class="guide-section">
              <h4 class="guide-title">不良反应</h4>
              <p class="guide-content">{{ drugInfo.sideEffects }}</p>
            </div>
            <div class="guide-section">
              <h4 class="guide-title">禁忌症</h4>
              <p class="guide-content">{{ drugInfo.contraindications }}</p>
            </div>
          </ion-card-content>
        </ion-card>

        <!-- 操作按钮 -->
        <div class="action-buttons">
          <ion-button expand="block" fill="solid" color="primary" @click="addToReminder">
            <ion-icon :icon="notifications" slot="start"></ion-icon>
            添加到用药提醒
          </ion-button>
          <ion-button expand="block" fill="outline" color="secondary" @click="consultDoctor">
            <ion-icon :icon="chatbubbles" slot="start"></ion-icon>
            咨询医生
          </ion-button>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { 
  IonPage, 
  IonHeader, 
  IonToolbar, 
  IonTitle, 
  IonContent, 
  IonCard, 
  IonCardHeader, 
  IonCardTitle, 
  IonCardContent, 
  IonButton, 
  IonIcon,
  IonBackButton,
  IonButtons
} from '@ionic/vue';
import { 
  notifications, 
  chatbubbles
} from 'ionicons/icons';
import { ref, onMounted } from 'vue';
import { useRouter, useRoute } from 'vue-router';

interface DrugInfo {
  id: string;
  name: string;
  genericName: string;
  brandName: string;
  category: string;
  type: string;
  icon: string;
  ingredients: string;
  indications: string;
  dosage: string;
  precautions: string;
  timing: string;
  method: string;
  sideEffects: string;
  contraindications: string;
}

const router = useRouter();
const route = useRoute();

const drugInfo = ref<DrugInfo>({
  id: '',
  name: '示例药品',
  genericName: '阿莫西林胶囊',
  brandName: '阿莫西林',
  category: '抗感染药',
  type: '西药',
  icon: 'medical',
  ingredients: '阿莫西林',
  indications: '用于敏感菌所致的各种感染',
  dosage: '成人一次0.5g，每6-8小时1次',
  precautions: '对青霉素过敏者禁用',
  timing: '饭后服用',
  method: '口服，用温开水送服',
  sideEffects: '偶见胃肠道反应、皮疹等',
  contraindications: '对青霉素类药物过敏者禁用'
});

const addToReminder = () => {
  // 导航到用药提醒页面，并传递药品信息
  router.push({
    path: '/medication-reminder',
    query: { drug: drugInfo.value.name }
  });
};

const consultDoctor = () => {
  // 导航到医生咨询页面
  router.push('/medication-consultation');
};

onMounted(() => {
  // 从路由参数获取药品ID，然后加载对应的药品信息
  const drugId = route.params.id as string;
  if (drugId) {
    loadDrugInfo(drugId);
  }
});

const loadDrugInfo = (id: string) => {
  // 这里应该根据ID从API加载药品信息
  // 目前使用模拟数据
  console.log('加载药品信息:', id);
};
</script>

<style scoped>
.custom-header {
  --background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  --color: white;
}

.app-title {
  font-weight: 600;
  font-size: 1.2rem;
}

.custom-content {
  --background: #f8f9fa;
}

.container {
  padding: 16px;
}

.drug-info-card, .drug-details-card, .medication-guide-card {
  margin-bottom: 16px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.card-title {
  font-size: 1.1rem;
  font-weight: 600;
  color: #2c3e50;
}

.drug-header {
  display: flex;
  align-items: center;
  padding: 16px 0;
}

.drug-icon {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 16px;
}

.drug-icon-img {
  font-size: 28px;
  color: white;
}

.drug-basic-info {
  flex: 1;
}

.drug-name {
  font-size: 1.3rem;
  font-weight: 600;
  color: #2c3e50;
  margin: 0 0 8px 0;
}

.drug-category {
  font-size: 0.9rem;
  color: #667eea;
  margin: 0 0 4px 0;
  font-weight: 500;
}

.drug-type {
  font-size: 0.8rem;
  color: #7f8c8d;
  margin: 0;
}

.detail-item {
  display: flex;
  margin-bottom: 12px;
  align-items: flex-start;
}

.detail-label {
  font-weight: 600;
  color: #2c3e50;
  min-width: 80px;
  margin-right: 8px;
}

.detail-value {
  color: #34495e;
  flex: 1;
  line-height: 1.5;
}

.guide-section {
  margin-bottom: 20px;
}

.guide-section:last-child {
  margin-bottom: 0;
}

.guide-title {
  font-size: 1rem;
  font-weight: 600;
  color: #2c3e50;
  margin: 0 0 8px 0;
}

.guide-content {
  color: #34495e;
  line-height: 1.6;
  margin: 0;
}

.action-buttons {
  margin-top: 24px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

ion-button {
  --border-radius: 8px;
  height: 48px;
  font-weight: 500;
}
</style>
