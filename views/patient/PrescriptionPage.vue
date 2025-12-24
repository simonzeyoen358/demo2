<template>
  <ion-page>
    <ion-header class="custom-header">
      <ion-toolbar>
        <ion-title class="page-title">我的处方</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content class="custom-content">
      <div class="container">
        <!-- 页面说明 -->
        <div class="page-description">
          <h2 class="description-title">我的处方</h2>
          <p class="description-subtitle">查看您的处方记录和药物信息</p>
        </div>

        <!-- 数据统计卡片 -->
        <ion-card class="stats-card">
          <ion-card-content>
            <div class="stats-grid">
              <div class="stat-item">
                <div class="stat-number">{{ prescriptions.length }}</div>
                <div class="stat-label">总处方数</div>
              </div>
              <div class="stat-item">
                <div class="stat-number">{{ activePrescriptions }}</div>
                <div class="stat-label">进行中</div>
              </div>
              <div class="stat-item">
                <div class="stat-number">{{ completedPrescriptions }}</div>
                <div class="stat-label">已完成</div>
              </div>
            </div>
          </ion-card-content>
        </ion-card>

        <!-- 处方列表卡片 -->
        <ion-card class="prescription-card">
          <ion-card-header>
            <ion-card-title class="card-title">处方记录</ion-card-title>
            <ion-card-subtitle class="card-subtitle">点击查看详细信息</ion-card-subtitle>
          </ion-card-header>
          <ion-card-content>
            <div v-if="prescriptions.length === 0" class="empty-state">
              <ion-icon :icon="documentText" class="empty-icon"></ion-icon>
              <p class="empty-title">暂无处方记录</p>
              <p class="empty-desc">您还没有任何处方记录</p>
            </div>
            
            <div v-else class="prescription-list">
              <div 
                v-for="prescription in prescriptions" 
                :key="prescription.id"
                class="prescription-item"
                @click="viewPrescription(prescription)"
              >
                <div class="prescription-header">
                  <div class="prescription-title">{{ prescription.title }}</div>
                  <div class="prescription-status" :class="`status-${prescription.status}`">
                    {{ getStatusText(prescription.status) }}
                  </div>
                </div>
                <div class="prescription-info">
                  <div class="info-item">
                    <ion-icon :icon="calendar" class="info-icon"></ion-icon>
                    <span>{{ prescription.date }}</span>
                  </div>
                  <div class="info-item">
                    <ion-icon :icon="person" class="info-icon"></ion-icon>
                    <span>{{ prescription.doctor }}</span>
                  </div>
                </div>
                <div class="prescription-medicines">
                  <span class="medicine-count">{{ prescription.medicines.length }}种药品</span>
                </div>
              </div>
            </div>
          </ion-card-content>
        </ion-card>

        <!-- 操作按钮 -->
        <div class="action-buttons">
          <ion-button expand="block" class="add-button" @click="addPrescription">
            <ion-icon :icon="add" slot="start"></ion-icon>
            添加处方
          </ion-button>
        </div>
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { 
  IonPage, 
  IonHeader, 
  IonToolbar, 
  IonTitle, 
  IonContent, 
  IonCard, 
  IonCardHeader, 
  IonCardTitle, 
  IonCardSubtitle,
  IonCardContent,
  IonButton,
  IonIcon
} from '@ionic/vue';
import { 
  documentText, 
  calendar, 
  person, 
  add
} from 'ionicons/icons';

// 模拟处方数据
const prescriptions = ref([
  {
    id: 1,
    title: '感冒用药处方',
    date: '2024-01-15',
    doctor: '李医生',
    status: 'active',
    medicines: ['感冒灵颗粒', '维生素C']
  },
  {
    id: 2,
    title: '高血压用药处方',
    date: '2024-01-10',
    doctor: '王医生',
    status: 'completed',
    medicines: ['降压药A', '降压药B']
  }
]);

const activePrescriptions = computed(() => 
  prescriptions.value.filter(p => p.status === 'active').length
);

const completedPrescriptions = computed(() => 
  prescriptions.value.filter(p => p.status === 'completed').length
);

const getStatusText = (status: string) => {
  const statusMap = {
    active: '进行中',
    completed: '已完成',
    expired: '已过期'
  };
  return statusMap[status as keyof typeof statusMap] || '未知';
};

const viewPrescription = (prescription: any) => {
  console.log('查看处方:', prescription);
  alert(`查看处方: ${prescription.title}`);
};

const addPrescription = () => {
  console.log('添加处方');
  alert('添加处方功能正在开发中');
};
</script>

<style scoped>
/* 自定义头部样式 */
.custom-header {
  --background: transparent;
  backdrop-filter: blur(10px);
}

.page-title {
  font-size: 20px;
  font-weight: 600;
  color: var(--ion-color-dark);
  text-align: center;
}

/* 内容区域样式 */
.custom-content {
  --background: transparent;
}

.container {
  padding: 20px 16px;
  min-height: calc(100vh - 56px);
}

/* 页面说明样式 */
.page-description {
  text-align: center;
  margin-bottom: 24px;
  padding: 20px 0;
}

.description-title {
  font-size: 24px;
  font-weight: 700;
  color: var(--ion-color-dark);
  margin: 0 0 8px 0;
  background: linear-gradient(135deg, var(--ion-color-primary), #1e88e5);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.description-subtitle {
  font-size: 14px;
  color: var(--ion-color-medium);
  margin: 0;
  font-weight: 400;
}

/* 统计卡片样式 */
.stats-card {
  margin-bottom: 20px;
  border-radius: var(--border-radius-large);
  overflow: hidden;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

.stat-item {
  text-align: center;
  padding: 16px 8px;
}

.stat-number {
  font-size: 24px;
  font-weight: 700;
  color: var(--ion-color-primary);
  margin-bottom: 4px;
}

.stat-label {
  font-size: 12px;
  color: var(--ion-color-medium);
  font-weight: 500;
}

/* 处方卡片样式 */
.prescription-card {
  margin-bottom: 20px;
  border-radius: var(--border-radius-large);
  overflow: hidden;
}

.card-title {
  font-size: 18px;
  font-weight: 600;
  color: var(--ion-color-dark);
  margin-bottom: 4px;
}

.card-subtitle {
  font-size: 13px;
  color: var(--ion-color-medium);
  font-weight: 400;
}

/* 空状态样式 */
.empty-state {
  text-align: center;
  padding: 40px 20px;
}

.empty-icon {
  font-size: 48px;
  color: var(--ion-color-medium);
  margin-bottom: 16px;
}

.empty-title {
  font-size: 16px;
  font-weight: 600;
  color: var(--ion-color-dark);
  margin: 0 0 8px 0;
}

.empty-desc {
  font-size: 14px;
  color: var(--ion-color-medium);
  margin: 0;
}

/* 处方列表样式 */
.prescription-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.prescription-item {
  background: rgba(255, 255, 255, 0.8);
  border: 1px solid rgba(41, 121, 255, 0.1);
  border-radius: var(--border-radius-medium);
  padding: 16px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.prescription-item:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(41, 121, 255, 0.15);
  border-color: var(--ion-color-primary);
}

.prescription-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.prescription-title {
  font-size: 16px;
  font-weight: 600;
  color: var(--ion-color-dark);
}

.prescription-status {
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: 500;
}

.status-active {
  background: rgba(16, 220, 96, 0.1);
  color: var(--ion-color-success);
}

.status-completed {
  background: rgba(41, 121, 255, 0.1);
  color: var(--ion-color-primary);
}

.status-expired {
  background: rgba(245, 61, 61, 0.1);
  color: var(--ion-color-danger);
}

.prescription-info {
  display: flex;
  gap: 16px;
  margin-bottom: 8px;
}

.info-item {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 13px;
  color: var(--ion-color-medium);
}

.info-icon {
  font-size: 14px;
}

.prescription-medicines {
  font-size: 12px;
  color: var(--ion-color-medium);
}

.medicine-count {
  background: rgba(41, 121, 255, 0.1);
  color: var(--ion-color-primary);
  padding: 2px 6px;
  border-radius: 8px;
  font-weight: 500;
}

/* 操作按钮样式 */
.action-buttons {
  margin-top: 20px;
}

.add-button {
  --background: linear-gradient(135deg, var(--ion-color-primary), #1e88e5);
  --color: white;
  --border-radius: var(--border-radius-medium);
  --box-shadow: var(--button-shadow);
  font-weight: 500;
  font-size: 16px;
  height: 48px;
  transition: all 0.3s ease;
}

.add-button:hover {
  transform: translateY(-2px);
  --box-shadow: 0 6px 20px rgba(41, 121, 255, 0.4);
}

/* 响应式设计 */
@media (max-width: 480px) {
  .container {
    padding: 16px 12px;
  }
  
  .description-title {
    font-size: 20px;
  }
  
  .description-subtitle {
    font-size: 13px;
  }
  
  .stat-number {
    font-size: 20px;
  }
  
  .prescription-item {
    padding: 12px;
  }
  
  .prescription-title {
    font-size: 15px;
  }
}

/* 动画效果 */
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.page-description,
.stats-card,
.prescription-card,
.action-buttons {
  animation: fadeInUp 0.6s ease-out;
}

.stats-card {
  animation-delay: 0.1s;
}

.prescription-card {
  animation-delay: 0.2s;
}

.action-buttons {
  animation-delay: 0.3s;
}
</style>
