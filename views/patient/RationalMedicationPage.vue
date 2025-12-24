<template>
  <ion-page>
    <ion-header class="custom-header">
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-back-button default-href="/"></ion-back-button>
        </ion-buttons>
        <ion-title class="app-title">合理用药</ion-title>
      </ion-toolbar>
    </ion-header>
    
    <ion-content class="custom-content">
      <div class="container">
        <!-- 页面介绍区域 -->
        <div class="introduction-section">
          <h2 class="section-title">药物分类导航</h2>
          <p class="section-description">选择您需要了解的药物类别，获取详细的用药指导信息</p>
        </div>
        
        <!-- 搜索栏 -->
        <div class="search-container">
          <ion-searchbar 
            v-model="searchQuery"
            placeholder="搜索药物类别"
            class="custom-searchbar"
            @ionChange="filterCategories"
          ></ion-searchbar>
        </div>
        
        <!-- 分类标签 -->
        <div class="category-tabs">
          <ion-segment v-model="selectedCategoryGroup" class="custom-segment">
            <ion-segment-button value="all" class="segment-button">
              <ion-label>全部</ion-label>
            </ion-segment-button>
            <ion-segment-button value="systemic" class="segment-button">
              <ion-label>全身用药</ion-label>
            </ion-segment-button>
            <ion-segment-button value="organ" class="segment-button">
              <ion-label>器官用药</ion-label>
            </ion-segment-button>
            <ion-segment-button value="special" class="segment-button">
              <ion-label>特殊用药</ion-label>
            </ion-segment-button>
          </ion-segment>
        </div>
        
        <!-- 药物类别网格 -->
        <div class="categories-grid">
          <div 
            v-for="category in filteredCategories" 
            :key="category.id"
            class="category-card"
            @click="navigateToCategory(category.id)"
          >
            <div class="category-icon-container">
              <img v-if="category.image" :src="category.image" class="category-image" />
              <ion-icon v-else :icon="category.icon" class="category-icon"></ion-icon>
            </div>
            <div class="category-info">
              <h3 class="category-name">{{ category.name }}</h3>
              <p class="category-desc">{{ category.description }}</p>
            </div>
            <ion-icon icon="chevron-forward" class="arrow-icon"></ion-icon>
          </div>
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
  IonSearchbar,
  IonIcon,
  IonBackButton,
  IonButtons,
  IonSegment,
  IonSegmentButton,
  IonLabel
} from '@ionic/vue';
import { 
  medical, 
  heart, 
  shieldCheckmark, 
  eye, 
  ear
} from 'ionicons/icons';
import digestiveSystemImage from '@/picture/digestivesystem.png';
import diabetesImage from '@/picture/diabetes.png';
import skinImage from '@/picture/skin.png';
import urinarySystemImage from '@/picture/urinarysystem.png';
import bloodSystemImage from '@/picture/bloodsystem.png';
import heartSystemImage from '@/picture/heartsystem.png';
import hormoneImage from '@/picture/hormone.png';
import earListenImage from '@/picture/ear-listen.png';
import muscleImage from '@/picture/muscle.png';
import tumorImage from '@/picture/tumor.png';
import breathSystemImage from '@/picture/breathsystem.png';
import eyeImage from '@/picture/eye.png';
import immunologyImage from '@/picture/immunology.png';
import antibioticsImage from '@/picture/antibiotics.png';
import antidoteImage from '@/picture/antidote.png';
import anthelminticImage from '@/picture/anthelmintic.png';
import vitaminImage from '@/picture/vitamin.png';
import { ref, computed } from 'vue';
import { useRouter } from 'vue-router';

interface DrugCategory {
  id: string;
  name: string;
  description: string;
  icon: any;
  group: 'systemic' | 'organ' | 'special';
  image?: string;
}

const router = useRouter();
const searchQuery = ref('');

// 17个药物类别数据
const drugCategories: DrugCategory[] = [
  {
    id: 'digestive',
    name: '消化系统药物',
    description: '治疗胃肠道疾病和代谢问题的药物',
    icon: medical,
    group: 'organ',
    image: digestiveSystemImage
  },
  {
    id: 'diabetes',
    name: '糖尿病药物',
    description: '控制血糖水平的药物',
    icon: medical,
    group: 'systemic',
    image: diabetesImage
  },
  {
    id: 'vitamins',
    name: '维生素及微量元素补充剂',
    description: '补充人体所需维生素和矿物质',
    icon: medical,
    group: 'special',
    image: vitaminImage
  },
  {
    id: 'blood',
    name: '血液和造血系统药物',
    description: '治疗血液相关疾病的药物',
    icon: medical,
    image: bloodSystemImage,
    group: 'systemic'
  },
  {
    id: 'cardiovascular',
    name: '心血管系统药物',
    description: '治疗心脏和血管疾病的药物',
    icon: heart,
    image: heartSystemImage,
    group: 'organ'
  },
  {
    id: 'dermatology',
    name: '皮肤科药物',
    description: '治疗各种皮肤疾病的药物',
    icon: medical,
    image: skinImage,
    group: 'organ'
  },
  {
    id: 'genitourinary',
    name: '泌尿生殖系统药和性激素',
    description: '治疗泌尿生殖系统疾病和性激素类药物',
    icon: medical,
    image: urinarySystemImage,
    group: 'organ'
  },
  {
    id: 'hormone',
    name: '全身激素制剂',
    description: '除性激素和胰岛素外的全身激素药物',
    icon: medical,
    image: hormoneImage,
    group: 'systemic'
  },
  {
    id: 'antiinfective',
    name: '抗感染药',
    description: '治疗细菌、病毒等感染的药物',
    icon: medical,
    group: 'systemic',
    image: antibioticsImage
  },
  {
    id: 'immuneserum',
    name: '免疫血清与免疫球蛋白',
    description: '增强免疫力的生物制品',
    icon: shieldCheckmark,
    image: immunologyImage,
    group: 'special'
  },
  {
    id: 'antineoplastic',
    name: '抗肿瘤药及免疫调节药',
    description: '治疗癌症和调节免疫系统的药物',
    icon: medical,
    image: tumorImage,
    group: 'systemic'
  },
  {
    id: 'musculoskeletal',
    name: '肌肉骨骼系统药物',
    description: '治疗骨骼肌肉疾病的药物',
    icon: medical,
    image: muscleImage,
    group: 'organ'
  },
  {
    id: 'antiparasitic',
    name: '抗寄生虫药物',
    description: '治疗寄生虫感染的药物',
    icon: medical,
    group: 'systemic',
    image: anthelminticImage
  },
  {    id: 'respiratory',    name: '呼吸系统药物',    description: '治疗呼吸系统疾病的药物',    icon: medical,    image: breathSystemImage,    group: 'organ'  },
  {
    id: 'ophthalmic',
    name: '眼科用药',
    description: '治疗眼部疾病的药物',
    icon: eye,
    image: eyeImage,
    group: 'organ'
  },
  {
    id: 'otologic',
    name: '耳科用药',
    description: '治疗耳部疾病的药物',
    icon: ear,
    image: earListenImage,
    group: 'organ'
  },
  {
    id: 'antidote',
    name: '解毒药和营养药',
    description: '用于解毒和营养补充的药物',
    icon: medical,
    group: 'special',
    image: antidoteImage
  }
];

const selectedCategoryGroup = ref('all');

// 过滤后的药物类别
const filteredCategories = computed(() => {
  let result = [...drugCategories];
  
  // 按分组过滤
  if (selectedCategoryGroup.value !== 'all') {
    result = result.filter(category => category.group === selectedCategoryGroup.value);
  }
  
  // 按搜索词过滤
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase();
    result = result.filter(category => 
      category.name.toLowerCase().includes(query) || 
      category.description.toLowerCase().includes(query)
    );
  }
  
  return result;
});

// 导航到药物类别详情页面
const navigateToCategory = (categoryId: string) => {
  router.push(`/drug-category/${categoryId}`);
};

// 过滤分类函数
const filterCategories = () => {
  // 搜索逻辑已通过computed实现
};
</script>

<style scoped>
/* 头部样式 */
.custom-header {
  --background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  --color: white;
}

ion-toolbar {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 56px;
}

ion-title {
  text-align: center;
  margin: 0;
  padding: 0;
  position: static;
  width: auto;
  flex: none;
}

.app-title {
  font-weight: 600;
  font-size: 1.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
}

/* 内容区域样式 */
.custom-content {
  --background: #f8f9fa;
}

.container {
  padding: 16px;
}

/* 介绍区域样式 */
.introduction-section {
  text-align: center;
  margin-bottom: 24px;
  height: 48px; /* 与分类标签高度保持一致 */
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.section-title {
  font-size: 1.5rem;
  font-weight: 600;
  color: #2c3e50;
  margin: 0 0 4px 0;
}

.section-description {
  font-size: 0.85rem;
  color: #7f8c8d;
  margin: 0;
  line-height: 1.2;
}

/* 搜索栏样式 */
.search-container {
  margin-bottom: 24px;
  height: 48px; /* 与分类标签高度保持一致 */
  display: flex;
  align-items: center;
}

/* 分类标签样式 */
.category-tabs {
  margin-bottom: 24px;
  height: 48px; /* 设置固定高度作为参照 */
  display: flex;
  align-items: center;
}

.custom-segment {
  --background: rgba(102, 126, 234, 0.1);
  border-radius: 8px;
  overflow: hidden;
}

.segment-button {
  --background: transparent;
  --color: #667eea;
  --background-checked: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  --color-checked: white;
  border-radius: 6px;
  margin: 4px;
  font-weight: 500;
}

.custom-searchbar {
  --background: white;
  --border-radius: 12px;
  --box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  --placeholder-color: #95a5a6;
}

/* 分类网格样式 */
.categories-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  gap: 16px;
}

/* 响应式设计 */
@media (max-width: 375px) {
  .categories-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .category-card-content {
    padding: 12px;
  }
  
  .category-icon {
    width: 50px;
    height: 50px;
  }
  
  .category-icon ion-icon {
    font-size: 24px;
  }
  
  .category-name {
    font-size: 0.9rem;
  }
}

@media (min-width: 768px) {
  .container {
    max-width: 720px;
    margin: 0 auto;
  }
  
  .categories-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (min-width: 1024px) {
  .container {
    max-width: 960px;
  }
  
  .categories-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}

.category-card {
  background: white;
  border-radius: 12px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  display: flex;
  align-items: center;
  transition: all 0.3s ease;
  cursor: pointer;
  border-left: 4px solid #667eea;
}

.category-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 16px rgba(102, 126, 234, 0.2);
}

.category-card:active {
  transform: scale(0.98);
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.05);
}

.category-icon-container {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: rgba(102, 126, 234, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 16px;
  flex-shrink: 0;
}

.category-icon {
  font-size: 28px;
  color: #667eea;
}

.category-image {
  width: 40px;
  height: 40px;
  object-fit: contain;
}

.category-info {
  flex: 1;
}

.category-name {
  font-size: 1.1rem;
  font-weight: 600;
  color: #2c3e50;
  margin: 0 0 4px 0;
}

.category-desc {
  font-size: 0.85rem;
  color: #7f8c8d;
  margin: 0;
  line-height: 1.4;
}

.arrow-icon {
  color: #667eea;
  font-size: 20px;
  opacity: 0.7;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .categories-grid {
    grid-template-columns: 1fr;
  }
  
  .category-card {
    padding: 12px;
  }
  
  .category-icon-container {
    width: 56px;
    height: 56px;
    margin-right: 12px;
  }
  
  .category-icon {
    font-size: 24px;
  }
  
  .category-name {
    font-size: 1rem;
  }
  
  .section-title {
    font-size: 1.3rem;
  }
}

@media (max-width: 480px) {
  .container {
    padding: 12px;
  }
  
  .introduction-section {
    margin-bottom: 16px;
  }
  
  .search-container {
    margin-bottom: 16px;
  }
}
</style>