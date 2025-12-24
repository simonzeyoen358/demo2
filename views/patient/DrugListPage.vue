<template>
  <ion-page>
    <ion-header class="custom-header">
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-back-button default-href="/rational-medication"></ion-back-button>
        </ion-buttons>
        <ion-title class="app-title">{{ categoryName }}</ion-title>
      </ion-toolbar>
    </ion-header>
    
    <ion-content class="custom-content">
      <div class="container">
        <!-- 子类别信息卡片 -->
        <ion-card class="subcategory-info-card">
          <ion-card-content class="subcategory-info-content">
            <div class="subcategory-details">
              <h2 class="subcategory-title-large">{{ categoryName }}</h2>
              <p class="subcategory-description">{{ subcategoryDescription }}</p>
              <div class="subcategory-meta">
                <span class="drug-count">{{ drugs.length }} 种药物</span>
              </div>
            </div>
          </ion-card-content>
        </ion-card>
        
        <!-- 搜索和排序 -->
        <div class="search-sort-container">
          <div class="search-container">
            <ion-searchbar
              v-model="searchQuery"
              placeholder="搜索药品"
              animated
              show-cancel-button="never"
              class="custom-searchbar"
            ></ion-searchbar>
          </div>
          <div class="sort-options">
            <ion-segment v-model="sortBy" class="custom-segment">
              <ion-segment-button value="name" class="segment-button">
                <ion-label>名称</ion-label>
              </ion-segment-button>
              <ion-segment-button value="common" class="segment-button">
                <ion-label>常用</ion-label>
              </ion-segment-button>
            </ion-segment>
          </div>
        </div>

        <!-- 空状态提示 -->
        <div v-if="sortedFilteredDrugs.length === 0" class="empty-state">
          <ion-icon name="medical-outline" class="empty-icon"></ion-icon>
          <p class="empty-text">暂无相关药品信息</p>
        </div>

        <!-- 药品列表 -->
        <ion-list class="drug-list" v-else>
          <ion-item 
            v-for="drug in sortedFilteredDrugs" 
            :key="drug.id" 
            class="drug-item"
            @click="navigateToDetail(drug.id)"
          >
            <div class="drug-item-left">
              <div class="drug-icon-small">
                <ion-icon :icon="drug.icon" class="drug-item-icon"></ion-icon>
              </div>
              <div class="drug-item-info">
                <div class="drug-name-row">
                  <h3 class="drug-item-name">{{ drug.name }}</h3>
                  <span v-if="drug.isCommon" class="common-badge">常用</span>
                </div>
                <p class="drug-item-category">{{ drug.genericName }}</p>
                <p class="drug-item-brief">{{ drug.brief }}</p>
                <div v-if="drug.warnings && drug.warnings.length > 0" class="warning-badge">
                  <ion-icon name="alert-circle" class="warning-icon"></ion-icon>
                  <span>用药需谨慎</span>
                </div>
              </div>
            </div>
            <ion-icon name="chevron-forward" class="forward-icon"></ion-icon>
          </ion-item>
        </ion-list>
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
  IonItem, 
  IonIcon, 
  IonBackButton,
  IonButtons,
  IonList,
  IonSearchbar,
  IonCard,
  IonCardContent,
  IonSegment,
  IonSegmentButton,
  IonLabel
} from '@ionic/vue';
import { ref, computed, onMounted } from 'vue';
import { useRouter, useRoute } from 'vue-router';
// 图标作为字符串在模板中使用，不需要导入ionicons图标组件

interface Drug {
  id: string;
  name: string;
  genericName: string;
  icon: string;
  brief: string;
  categoryId: string;
  isCommon: boolean;
  warnings: string[];
}

const router = useRouter();
const route = useRoute();
const searchQuery = ref('');
const drugs = ref<Drug[]>([]);
const categoryName = ref('');
const sortBy = ref('name');
const subcategoryDescription = ref('');
const parentCategoryName = ref('');

// 子类别描述映射
const categoryDescriptions: Record<string, string> = {
  'anti-peptic-ulcer': '包含：抗酸药、H2受体阻断药、质子泵抑制药、胃黏膜保护药、前列腺素类、其他',
  'digestive-aid': '一类能够补充消化酶、促进消化液分泌或调节胃肠功能，从而帮助机体消化食物、缓解消化不良症状的药物。',
  'gastrointestinal-antispasmodic': '是缓解胃肠道平滑肌痉挛性疼痛的药物，核心机制为松弛痉挛的胃肠壁肌肉，快速止痛。',
  'prokinetic-antiemetic': '促肠胃动力药可增强胃肠蠕动，促进胃排空与肠道传输，适用于消化不良、胃食管反流、胃轻瘫等；止吐药通过抑制呕吐中枢或阻断神经信号缓解恶心呕吐，常用于化疗、术后、晕动病等场景；催吐药通过刺激胃黏膜诱发呕吐，仅用于误食毒物等紧急情况，但需严格评估风险。三者均需遵医嘱使用，避免自行滥用。',
  'antidiarrheal-laxative': '止泻药通过减少肠道蠕动或吸附毒素、水分来缓解腹泻，适用于急性肠炎、感染性腹泻等，需注意补充水分防止脱水；泻药通过促进肠道蠕动、软化粪便或增加水分来帮助排便，适用于便秘、肠道准备等，长期滥用可能导致依赖或电解质紊乱。',
  'intestinal-microecology': '肠道微生态药是通过调节肠道菌群平衡来改善肠道功能的药物，主要作用包括补充有益菌、促进菌群平衡或抑制有害菌生长。适用于腹泻、便秘、肠易激综合征、炎症性肠病等肠道功能紊乱，以及抗生素相关菌群失调的辅助治疗。',
  'hepatobiliary-disease': '包含：治肝性脑疾病药、治疗肝炎辅助药、利胆药',
  'pancreatitis-therapy': '治疗胰腺炎药主要通过抑制胰腺外分泌、控制炎症反应、缓解腹痛及支持器官功能来改善病情。例如抑制胃酸/胰液分泌以减少胰腺刺激，抗感染治疗预防或治疗胰腺坏死，镇痛药物缓解剧烈腹痛，同时配合营养支持（如肠内/肠外营养）维持代谢平衡。',
  'antacid': '是用于中和胃酸、降低胃内酸度，迅速缓解胃灼热、疼痛等症状的弱碱性无机化合物，通过直接中和胃酸而非抑制胃酸分泌来发挥作用，适用于胃酸过多引起的多种消化系统疾病。',
  'h2-receptor-antagonist': '一类通过竞争性阻断胃壁细胞基底膜上的H2受体，抑制组胺与受体结合，从而减少胃酸分泌的药物。这类药物主要作用于胃酸分泌的中间环节，对基础胃酸分泌的抑制作用最强，尤其适用于夜间胃酸分泌的控制，但对其他途径（如胃泌素、乙酰胆碱）刺激引起的胃酸分泌抑制作用相对较弱。',
  'proton-pump-inhibitor': '一类通过不可逆地抑制胃壁细胞顶端膜上的H+-K+-ATP酶（质子泵），阻断胃酸分泌的最后步骤，从而强效抑制胃酸分泌的药物。这类药物作用于胃酸分泌的终末环节，能够抑制各种刺激（包括组胺、胃泌素、乙酰胆碱等）引起的胃酸分泌，是目前抑酸作用最强、最持久的药物。',
  'gastric-mucosa-protective': '一类通过增加胃黏膜血流、促进黏液和碳酸氢盐分泌、增强胃黏膜屏障功能，或在胃黏膜表面形成保护膜，从而预防和治疗胃黏膜损伤并促进组织修复的药物。这类药物不直接抑制胃酸分泌，而是通过增强胃黏膜自身防御机制，防止胃酸、胃蛋白酶等对胃黏膜的进一步损伤。',
  'prostaglandin': '该类药物能够作用于胃壁细胞，抑制基础及刺激后的胃酸分泌，其抑酸作用的强度与药物剂量呈正比。它们能够通过增加胃黏膜血流量、促进胃黏液和碳酸氢盐的合成与分泌，从而增强胃黏膜屏障功能，防止胃酸、胃蛋白酶及有害物质对胃黏膜造成损伤或坏死，起到保护胃黏膜的作用。',
  'other-ulcer': '其他抗消化性溃疡病药物',
  'other-digestive': '其他消化系统相关药物',
  'oral-preparation': '是直接作用于口腔黏膜、牙齿或咽喉的药物制剂，核心特点为局部快速起效、减少全身吸收风险。',
  'insulin': '是外源性补充或模拟人体胰岛素的降糖药物，核心作用是通过促进葡萄糖摄取利用、抑制肝糖输出来降低血糖，是1型糖尿病患者的必需治疗，也是2型糖尿病患者在口服药失效或存在禁忌时的关键选择。',
  'oral-hypoglycemic': '是通过口服途径降低血糖的药物，主要用于2型糖尿病患者的血糖控制。',
  'antithrombotic': '抗血栓形成药通过抑制血小板聚集、抗凝或溶解血栓等机制，预防或治疗动脉/静脉血栓形成，是心脑血管疾病（如心梗、脑梗）、深静脉血栓等的关键防治药物。',
  'antihemorrhagic': '抗出血药通过促进凝血、收缩血管或抑制纤溶等机制实现止血功能，主要用于手术、创伤、出血性疾病（如血友病）或消化道/泌尿系统出血等场景。',
  'antianemic': '抗贫血药是用于纠正贫血状态、恢复血红蛋白及红细胞正常水平的药物，核心机制包括补充造血必需物质（如铁、叶酸、维生素B₁₂）、刺激骨髓造血功能或调节免疫异常。适用于各类贫血（如缺铁性、营养性、慢性病性等），需先明确贫血病因后针对性使用。',
  'cardiac-disease-therapy': '用于治疗各种心脏疾病的药物。',
  'cardiotonic': '强心药（正性肌力药）是选择性增强心肌收缩力的药物，主要用于治疗充血性心力衰竭（CHF）。',
  'other-cardiac-stimulant': '其他具有心脏兴奋作用的药物。',
  'vasodilator': '该类药物是一类通过直接或间接作用舒张血管平滑肌、降低血管阻力、改善血液循环的药物。',
  'other-cardiac-medications': '其他用于治疗心脏疾病的药物。',
  'antiarrhythmic': '该类药物是用于治疗心律失常的专用药物，通过调节心脏电生理活动，恢复或维持正常心跳节律及速率。',
  'antihypertensive': '用于降低血压，治疗高血压的药物。',
  'central-antiadrenergic': '该类药物是一类通过阻断或调节中枢神经系统（尤其是脑干、脊髓）肾上腺素能受体活性，抑制交感神经兴奋性，从而产生镇静、降压、抗焦虑或抗戒断等临床效应的药物。',
  'peripheral-antiadrenergic': '该类药物是一类通过阻断外周肾上腺素受体（α、β受体），拮抗肾上腺素、去甲肾上腺素或拟肾上腺素药的外周效应，从而产生血管扩张、血压下降、心率减慢等作用的药物。',
  'small-artery-smooth-muscle': '该类药物通过直接或间接调节小动脉平滑肌细胞的收缩与舒张功能，改变血管张力及血流动力学，从而影响血压、血流分布及器官灌注。',
  'diuretic': '该类药物通过调节肾脏对电解质（如钠、氯、钾）及水分的重吸收与排泄功能，增加尿液生成量及排出速率，从而减少体内循环血量、降低血管内容量负荷、调节渗透压及电解质平衡。其核心作用机制聚焦于影响肾小管及集合管的离子转运过程，最终实现体液潴留减少、血压调控或水肿缓解的生理效应。',
  'peripheral-vasodilator': '一类通过直接或间接舒张外周血管（如小动脉、静脉）平滑肌，降低外周血管阻力，调节局部或全身血流动力学，从而改善组织器官灌注、减轻心脏前后负荷或缓解血管痉挛状态的药物。其核心作用机制聚焦于对周围血管平滑肌收缩-舒张功能的调控，最终实现血压调节、循环容量优化或血管痉挛缓解的生理效应。',
  'vascular-protector': '保护血管内皮细胞，改善血管功能的药物。',
  'selective-receptor-antagonist': '一类通过高度特异性结合并阻断心血管系统中特定受体（如α、β肾上腺素受体、血管紧张素Ⅱ受体等），拮抗内源性配体或激动剂的生物效应，从而精准调控血压、心率、血管张力或心肌收缩力等生理功能，最终实现心血管疾病治疗目标的药物。',
  'alpha-beta-receptor-antagonist': '一类通过同时阻断心血管系统中α肾上腺素受体（如α₁、α₂）和β肾上腺素受体（如β₁、β₂）的生物活性，拮抗内源性儿茶酚胺（如去甲肾上腺素、肾上腺素）或外源性激动剂的作用，从而协同调控血管张力、心率、心肌收缩力及外周阻力，最终实现血压调节、心肌耗氧量减少或血管痉挛缓解等心血管保护效应的药物。其核心特征在于对α、β受体的双重选择性阻断作用。',
  'calcium-antagonist': '阻断钙通道，扩张血管，降低血压的药物。',
  'vascular-selective-calcium-antagonist': '一类通过高度特异性阻断血管平滑肌细胞膜上的钙离子通道（如L型电压依赖性钙通道），抑制细胞外钙离子内流，从而选择性诱导血管平滑肌舒张、降低外周血管阻力、调节局部或全身血流动力学，最终实现血压调控、血管痉挛缓解或器官灌注改善的药物。',
  'cardiac-selective-calcium-antagonist': '一类通过高度特异性阻断心脏心肌细胞膜上的钙离子通道（如L型电压依赖性钙通道），抑制细胞外钙离子内流，从而直接调节心肌收缩力、心率、房室传导及心脏电生理活动，最终实现心肌耗氧量减少、心绞痛缓解或心律失常控制的药物。',
  'angiotensin-receptor-antagonist': '一类通过高度特异性阻断心脏心肌细胞膜上的钙离子通道（如L型电压依赖性钙通道），抑制细胞外钙离子内流，从而直接调节心肌收缩力、心率、房室传导及心脏电生理活动，最终实现心肌耗氧量减少、心绞痛缓解或心律失常控制的药物。',
  'lipid-regulating-drugs': '用于调节血脂水平的药物。',
  'hmg-coa-reductase-inhibitor': '一类通过特异性抑制肝脏中羟甲戊二酰辅酶A（HMG-CoA）还原酶活性，阻断内源性胆固醇生物合成限速步骤，从而降低血浆总胆固醇、低密度脂蛋白胆固醇（LDL-C）水平，并调节脂蛋白代谢的药物。',
  'fibrates': '一类通过特异性激活过氧化物酶体增殖物激活受体α（PPAR-α），增强脂蛋白脂酶活性，促进极低密度脂蛋白（VLDL）分解代谢及甘油三酯清除，同时抑制肝脏合成甘油三酯并调节脂蛋白转运，最终实现血浆甘油三酯水平显著降低、低密度脂蛋白胆固醇（LDL-C）适度降低及高密度脂蛋白胆固醇（HDL-C）升高的脂质代谢调控药物。',
  // 皮肤科药物新分类描述
  'emollient-protective': '润滑剂通常是指那些富含油脂的物质。它们的主要作用是填充在干燥、粗糙的皮肤角质细胞间隙中，通过增加皮肤的水合作用（即锁住水分），使皮肤变得柔软、平滑，并减少干燥和脱屑。',
  'emollient': '一类富含油脂成分的润肤药物，通过填充干燥、粗糙皮肤角质细胞间隙，增加皮肤水合作用，有效锁住水分，使皮肤恢复柔软、平滑状态，显著减少干燥和脱屑现象。',
  'wound-ulcer-therapy': '一类通过促进创面修复、抑制病原微生物增殖、调节局部炎症反应或改善微循环等机制，直接作用于皮肤或黏膜损伤部位，加速创伤愈合、控制溃疡进展、减少瘢痕形成或预防继发感染的药物。',
  'wound-ulcer': '一类专门用于治疗各种创伤和溃疡的外用药物，通过促进创面修复、抑制病原微生物增殖、调节局部炎症反应或改善微循环等机制，直接作用于皮肤或黏膜损伤部位，加速创伤愈合、控制溃疡进展、减少瘢痕形成或预防继发感染。',
  'psoriasis-therapy': '一类通过调节免疫异常、抑制角质形成细胞过度增殖或改善皮肤炎症反应等核心机制，直接作用于银屑病病理环节（如红斑、鳞屑、皮损形成或关节损害），实现疾病症状控制、复发减少及生活质量提升的皮肤科专用药物。',
  'antipsoriatic': '一类通过调节免疫异常、抑制角质形成细胞过度增殖或改善皮肤炎症反应等核心机制，直接作用于银屑病病理环节（如红斑、鳞屑、皮损形成或关节损害），实现疾病症状控制、复发减少及生活质量提升的皮肤科专用药物。',
  'antibacterial-chemotherapeutic': '皮肤病用抗菌药和化疗药物',
  'antifungal-dermatology': '指用于治疗由细菌、真菌、支原体等病原微生物引起的皮肤感染性疾病的药物。在皮肤科领域特指用于治疗皮肤恶性肿瘤（如基底细胞癌、皮肤T细胞淋巴瘤）或某些免疫介导的炎症性皮肤病（如严重银屑病、天疱疮）的化学治疗药物。',
  'vitamins': '维生素是人体无法自行合成或合成量不足的微量营养素，需通过饮食或补充剂获取。它们参与能量代谢、免疫调节、细胞修复等关键生理过程，对维持视力、凝血、神经功能等至关重要。',
  'minerals': '是用于补充人体必需矿物质（如钙、铁、锌等）的膳食补充产品，主要针对饮食摄入不足或特定生理需求（如孕期、老年人）。',
  'blood-substitute': '血液代用品是指具有载氧功能、维持血液渗透压和酸碱平衡及扩充血容量的人工制剂。灌注液是指通过灌注方式将药物或液体直接送达特定病变部位或需要治疗区域的液体药物。这类产品在手术和治疗过程中发挥着重要作用。',
  'electrolyte-affecting': '影响电解质平衡的药物是指能够调节机体水电解质平衡、维持正常体液容量和渗透压、纠正电解质紊乱的药物。这类药物通过影响肾脏的排泄功能、调节体液中电解质浓度等方式发挥作用。',
  'other-hematology': '其他血液和造血系统相关药物。',
  'antibiotic-dermatology': '用于治疗皮肤病的抗生素药物',
  'corticosteroid-dermatology': '用于治疗皮肤病的皮质甾体激素类药物',
  'dermatological-medications': '用于治疗各种皮肤疾病的药物',
  'antipruritic': '皮肤科用药指依据《中国药典》四部通用技术要求，专用于皮肤疾病诊断、治疗或预防的药物制剂总称。',
  'other-dermatology': '其他用于治疗皮肤疾病的药物',
  'antimicrobial-disinfectant': '抗菌剂是通过抑制或杀灭皮肤及附属器官（如毛囊、皮脂腺）中病原微生物（如细菌、真菌、支原体等）活性发挥作用的制剂。消毒剂是用于皮肤表面消毒以杀灭或清除传播媒介上病原微生物（如细菌、病毒、真菌等），使其达到无害化标准的制剂。',
  'antiacne-preparations': '用于治疗痤疮的药物制剂',
  'antiacne': '抗痤疮药是通过调节毛囊皮脂腺功能、抑制病原微生物增殖、抗炎及修复皮肤屏障等机制，专门用于治疗痤疮（毛囊皮脂腺慢性炎症性疾病）的制剂总称。',
  // 泌尿生殖系统药和性激素新分类描述
  'gynecological-antimicrobial': '妇科抗感染药物是指治疗妇科病原体感染的药物，涵盖抗微生物药（含抗生素、合成抗菌药、抗病毒药）和抗寄生虫药。其作用机制包括抑制病原体生长、杀灭病原体或调节免疫反应。抗菌药物：特指对细菌具有杀灭或抑制作用的药物。',
  'other-gynecological': '用于治疗其他妇科疾病的药物',
  'sex-hormone': '用于调节和补充性激素的药物',
  'androgen': '以睾酮为主，由睾丸间质细胞分泌，促进男性生殖器官发育、精子生成、第二性征（如胡须、喉结）及肌肉骨骼生长，同时影响性欲。女性卵巢及肾上腺皮质亦少量分泌，参与维持生理平衡。',
  'estrogen': '以雌二醇（活性最强）为代表，由卵巢卵泡颗粒细胞分泌，主导女性生殖器官发育、月经周期调节及第二性征（如乳房发育、骨盆增宽）。男性体内少量存在，参与骨密度维持和脂质代谢。',
  'progestogen': '以孕酮为代表，由卵巢黄体和胎盘分泌，主要功能是维持子宫内膜稳定性，支持胚胎着床和妊娠，抑制子宫收缩防止流产，并参与月经周期调节（如转化子宫内膜为分泌期）。',
  // 全身激素制剂新分类描述
  'corticotropin-pituitary-hypothalamic': '包含：促皮质素、垂体和下丘脑激素及其类似物',
  'pituitary-hypothalamic': '促皮质素（ACTH）是由垂体前叶嗜碱细胞分泌的含39个氨基酸的多肽类激素，是肾上腺皮质功能的核心调节因子。垂体激素分为腺垂体激素和神经垂体激素。下丘脑激素是由下丘脑神经核团分泌的肽类激素，包括促甲状腺激素释放激素（TRH）、促性腺激素释放激素（GnRH）、生长激素释放激素（GHRH）、促皮质素释放激素（CRH）及抑制性激素（如生长抑素），通过垂体门脉系统调控垂体前叶激素合成，形成"下丘脑-垂体-靶腺"三级调控网络。',
  'glucocorticoid': '全身用皮质激素类指通过口服、注射或吸入等途径给药后，经血液循环广泛分布于全身各组织器官，发挥系统性抗炎、免疫抑制、调节代谢等作用的激素类药物，排除局部用药（如皮肤软膏、滴眼液）。',
  'thyroid-hormone': '甲状腺治疗用药通过补充外源性激素、抑制激素合成/释放、调节免疫反应或破坏甲状腺组织等途径，纠正甲状腺功能异常（如亢进、减退、结节、炎症）或相关并发症。'
};

// 父类别名称映射
const parentCategoryNames: Record<string, string> = {
  'anti-peptic ulcer': '消化系统药物',
  'digestive-aid': '消化系统药物',
  'gastrointestinal-antispasmodic': '消化系统药物',
  'prokinetic-antiemetic': '消化系统药物',
  'antidiarrheal-laxative': '消化系统药物',
  'intestinal-microecology': '消化系统药物',
  'hepatobiliary-disease': '消化系统药物',
  'pancreatitis-therapy': '消化系统药物',
  'other-digestive': '消化系统药物',
  'oral-preparation': '消化系统药物',
  'antacid': '抗消化性溃疡病',
  'h2-receptor-antagonist': '抗消化性溃疡病',
  'proton-pump-inhibitor': '抗消化性溃疡病',
  'gastric-mucosa-protective': '抗消化性溃疡病',
  'prostaglandin': '抗消化性溃疡病',
  'other-ulcer': '抗消化性溃疡病',
  'insulin': '糖尿病药物',
  'oral-hypoglycemic': '糖尿病药物',
  'antithrombotic': '血液和造血系统药物',
  'antihemorrhagic': '血液和造血系统药物',
  'antianemic': '血液和造血系统药物',
  'cardiac-disease-therapy': '心血管系统药物',
  'cardiotonic': '心血管系统药物',
  'other-cardiac-stimulant': '心血管系统药物',
  'vasodilator': '心血管系统药物',
  'other-cardiac-medications': '心血管系统药物',
  'antiarrhythmic': '心血管系统药物',
  'antihypertensive': '心血管系统药物',
  'central-antiadrenergic': '心血管系统药物',
  'peripheral-antiadrenergic': '心血管系统药物',
  'small-artery-smooth-muscle': '心血管系统药物',
  'diuretic': '心血管系统药物',
  'peripheral-vasodilator': '心血管系统药物',
  'vascular-protector': '心血管系统药物',
  'selective-receptor-antagonist': '心血管系统药物',
  'alpha-beta-receptor-antagonist': '心血管系统药物',
  'calcium-antagonist': '心血管系统药物',
  'vascular-selective-calcium-antagonist': '心血管系统药物',
  'cardiac-selective-calcium-antagonist': '心血管系统药物',
  'angiotensin-receptor-antagonist': '心血管系统药物',
  'lipid-regulating-drugs': '心血管系统药物',
  'hmg-coa-reductase-inhibitor': '心血管系统药物',
  'fibrates': '心血管系统药物',
  // 皮肤科药物新分类父类别映射
  'emollient-protective': '皮肤科药物',
  'emollient': '润肤剂和保护剂类',
  'wound-ulcer-therapy': '皮肤科药物',
  'wound-ulcer': '治疗伤口和溃疡药',
  'psoriasis-therapy': '皮肤科药物',
  'antipsoriatic': '治疗银屑病药',
  'antibacterial-chemotherapeutic': '皮肤科药物',
  'antifungal-dermatology': '皮肤病用抗菌药和化疗药物',
  'antibiotic-dermatology': '皮肤病用抗菌药和化疗药物',
  'corticosteroid-dermatology': '皮肤病用抗菌药和化疗药物',
  'vitamins': '营养补充剂',
  'minerals': '营养补充剂',
  'blood-substitute': '血液和造血系统药物',
  'electrolyte-affecting': '血液和造血系统药物',
  'other-hematology': '血液和造血系统药物',
  'dermatological-medications': '皮肤科药物',
  'antipruritic': '皮肤科用药指依据《中国药典》四部通用技术要求，专用于皮肤疾病诊断、治疗或预防的药物制剂总称。',
  'other-dermatology': '皮肤科用药',
  'antimicrobial-disinfectant': '皮肤科药物',
  'antiacne-preparations': '皮肤科药物',
  'antiacne': '抗痤疮制剂',
  // 泌尿生殖系统药和性激素新分类父类别映射
  'gynecological-antimicrobial': '泌尿生殖系统药和性激素',
  'other-gynecological': '泌尿生殖系统药和性激素',
  'sex-hormone': '泌尿生殖系统药和性激素',
  'androgen': '性激素',
  'estrogen': '性激素',
  'progestogen': '性激素',
  // 全身激素制剂新分类父类别映射
  'corticotropin-pituitary-hypothalamic': '全身激素制剂',
  'pituitary-hypothalamic': '促皮质素，垂体和下丘脑激素及类似物',
  'parathyroid': '促皮质素，垂体和下丘脑激素及类似物',
  'growth-hormone': '促皮质素，垂体和下丘脑激素及类似物'
};

// 计算过滤后的药品列表
const filteredDrugs = computed(() => {
  if (!searchQuery.value.trim()) {
    return drugs.value;
  }
  
  const query = searchQuery.value.toLowerCase();
  return drugs.value.filter(drug => 
    drug.name.toLowerCase().includes(query) ||
    drug.genericName.toLowerCase().includes(query) ||
    drug.brief.toLowerCase().includes(query)
  );
});

// 计算排序后的药品列表
const sortedFilteredDrugs = computed(() => {
  const result = [...filteredDrugs.value];
  
  if (sortBy.value === 'common') {
    // 先显示常用药物，然后按名称排序
    return result.sort((a, b) => {
      if (a.isCommon && !b.isCommon) return -1;
      if (!a.isCommon && b.isCommon) return 1;
      return a.name.localeCompare(b.name);
    });
  } else {
    // 按名称排序
    return result.sort((a, b) => a.name.localeCompare(b.name));
  }
});

// 导航到药品详情页
const navigateToDetail = (drugId: string) => {
  router.push(`/drug-detail/${drugId}`);
};

// 加载药品列表数据
const loadDrugList = () => {
  // 从路由参数获取类别ID
  const categoryId = route.params.id as string;
  
  // 设置类别名称（实际应该从API获取）
  const categoryNames: Record<string, string> = {
   'anti-peptic-ulcer': '抗消化性溃疡病',
  'digestive-aid': '助消化药',
  'gastrointestinal-antispasmodic': '胃肠解痉药',
  'prokinetic-antiemetic': '促肠胃动力药和止吐药催吐药',
  'antidiarrheal-laxative': '止泻药与泻药',
  'intestinal-microecology': '肠道微生态药',
  'hepatobiliary-disease': '治疗肝胆疾病药',
  'pancreatitis-therapy': '治疗胰腺炎药',
  'antacid': '抗酸药',
  'h2-receptor-antagonist': 'H2受体阻断药',
  'proton-pump-inhibitor': '质子泵抑制药',
  'gastric-mucosa-protective': '胃粘膜保护药',
  'prostaglandin': '前列腺素药',
  'other-ulcer': '其他',
  'vitamins': '维生素',
  'minerals': '矿物质补充剂',
  'blood-substitute': '血液代用品和灌注液',
  'electrolyte-affecting': '影响电解质的药物',
  'other-hematology': '其他',
  'other-digestive': '其它',
    'oral-preparation': '口腔制剂',
    'insulin': '胰岛素类药物',
    'oral-hypoglycemic': '口服降血糖药',
    'antithrombotic': '抗血栓形成药',
    'antihemorrhagic': '抗出血药',
    'antianemic': '抗贫血药',
    'cardiac-disease-therapy': '心脏疾病治疗药',
    'cardiotonic': '强心药',
    'other-cardiac-stimulant': '其他心脏兴奋药',
    'vasodilator': '血管扩张药',
    'other-cardiac-medications': '其他心脏疾病用药',
    'antiarrhythmic': '抗心律失常药',
    'antihypertensive': '抗高血压药',
    'central-antiadrenergic': '中枢作用的抗肾上腺素能药',
    'peripheral-antiadrenergic': '外周作用的抗肾上腺素能药',
    'small-artery-smooth-muscle': '作用于小动脉平滑肌的药物',
    'diuretic': '利尿剂',
    'peripheral-vasodilator': '周围血管扩张药',
    'vascular-protector': '血管保护剂',
    'selective-receptor-antagonist': '选择性受体拮抗剂',
    'alpha-beta-receptor-antagonist': 'α和β受体拮抗剂',
    'calcium-antagonist': '钙拮抗剂',
    'vascular-selective-calcium-antagonist': '主要作用于血管的选择性钙拮抗剂',
    'cardiac-selective-calcium-antagonist': '直接作用于心脏的选择性钙拮抗剂',
    'angiotensin-receptor-antagonist': '血管紧张素I受体拮抗剂',
    'lipid-regulating-drugs': '调节血脂药',
    'hmg-coa-reductase-inhibitor': '羟甲戊二酰辅酶A还原酶抑制剂',
    'fibrates': '贝特类',
    // 皮肤科药物新分类名称映射
    'emollient-protective': '润肤剂和保护剂类',
    'emollient': '润肤药和护肤药',
    'wound-ulcer-therapy': '治疗伤口和溃疡药',
    'wound-ulcer': '创伤和溃疡治疗药',
    'psoriasis-therapy': '治疗银屑病药',
    'antipsoriatic': '抗银屑病药',
    'antibacterial-chemotherapeutic': '皮肤病用抗菌药和化疗药物',
    'antifungal-dermatology': '皮肤病用抗真菌药',
    'antibiotic-dermatology': '皮肤病用抗生素',
    'corticosteroid-dermatology': '皮质甾体激素类皮肤病治疗药',
    'dermatological-medications': '皮肤科用药',
    'antipruritic': '皮肤科用药',
    'other-dermatology': '其它治疗皮肤病药物',
    'antimicrobial-disinfectant': '抗菌剂和消毒剂',
    'antiacne-preparations': '抗痤疮制剂',
    'antiacne': '抗痤疮药',
    // 泌尿生殖系统药和性激素新分类名称映射
    'gynecological-antimicrobial': '妇产抗感染药和抗菌药',
    'other-gynecological': '其他妇科用药',
    'sex-hormone': '性激素',
    'androgen': '雄激素',
    'estrogen': '雌激素',
    'progestogen': '孕激素',
    // 全身激素制剂新分类名称映射
    'corticotropin-pituitary-hypothalamic': '促皮质素，垂体和下丘脑激素及类似物',
    'pituitary-hypothalamic': '促皮质素，垂体和下丘脑激素及类似物',
    'glucocorticoid': '全身用皮质激素类',
    'thyroid-hormone': '甲状腺治疗用药'
  };
  
  categoryName.value = categoryNames[categoryId] || '药品列表';
  subcategoryDescription.value = categoryDescriptions[categoryId] || '暂无详细描述';
  parentCategoryName.value = parentCategoryNames[categoryId] || '其他类别';
  
  // 模拟药品数据（实际应该从API获取）
  // 根据不同的categoryId返回不同的药品列表
  const mockDrugs: Drug[] = [
    {
      id: `drug-${categoryId}-1`,
      name: '阿莫西林胶囊',
      genericName: '阿莫西林',
      icon: 'medical',
      brief: '用于敏感菌所致的各种感染',
      categoryId,
      isCommon: true,
      warnings: ['对青霉素过敏者禁用']
    },
    {
      id: `drug-${categoryId}-2`,
      name: '布洛芬缓释胶囊',
      genericName: '布洛芬',
      icon: 'medical',
      brief: '用于缓解轻至中度疼痛',
      categoryId,
      isCommon: true,
      warnings: ['活动性消化道溃疡患者禁用']
    },
    {
      id: `drug-${categoryId}-3`,
      name: '盐酸雷尼替丁片',
      genericName: '雷尼替丁',
      icon: 'medical',
      brief: '用于缓解胃酸过多所致的胃痛、胃灼热感',
      categoryId,
      isCommon: true,
      warnings: ['严重肾功能不全患者慎用']
    },
    {
      id: `drug-${categoryId}-4`,
      name: '多潘立酮片',
      genericName: '多潘立酮',
      icon: 'medical',
      brief: '用于消化不良、腹胀、恶心、呕吐',
      categoryId,
      isCommon: true,
      warnings: ['中重度肝功能不全患者慎用']
    },
    {
      id: `drug-${categoryId}-5`,
      name: '维生素C片',
      genericName: '维生素C',
      icon: 'medical',
      brief: '用于预防和治疗维生素C缺乏症',
      categoryId,
      isCommon: false,
      warnings: []
    }
  ];
  
  drugs.value = mockDrugs;
};

onMounted(() => {
  loadDrugList();
});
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

.search-container {
  padding: 12px 16px 0;
}

.custom-searchbar {
  --background: white;
  --border-radius: 8px;
  --box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.container {
  padding: 16px;
}

.drug-list {
  width: 100%;
}

.drug-item {
  background-color: white;
  border-radius: 12px;
  margin-bottom: 12px;
  padding: 12px 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  --inner-padding-end: 16px;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.drug-item:active {
  transform: scale(0.98);
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.05);
}

.drug-item-left {
  display: flex;
  align-items: center;
  flex: 1;
}

.drug-icon-small {
  width: 50px;
  height: 50px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 12px;
  flex-shrink: 0;
}

.drug-item-icon {
  font-size: 24px;
  color: white;
}

.drug-item-info {
    flex: 1;
    min-width: 0;
  }

  .drug-name-row {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 4px;
  }

  .drug-item-name {
    font-size: 1.1rem;
    font-weight: 600;
    color: black;
    margin: 0;
    flex: 1;
  }

  .common-badge {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    font-size: 0.7rem;
    padding: 2px 8px;
    border-radius: 12px;
    font-weight: 500;
  }

  .drug-item-category {
    font-size: 0.9rem;
    color: #667eea;
    margin: 0 0 4px 0;
    font-weight: 500;
  }

  .drug-item-brief {
    font-size: 0.85rem;
    color: #7f8c8d;
    margin: 0 0 4px 0;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .warning-badge {
    display: flex;
    align-items: center;
    gap: 4px;
    background-color: #fff3cd;
    color: #856404;
    padding: 4px 8px;
    border-radius: 4px;
    font-size: 0.75rem;
    width: fit-content;
  }

  .warning-icon {
    font-size: 1rem;
  }

  .forward-icon {
    font-size: 1.2rem;
    color: #bdc3c7;
    align-self: center;
  }

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  text-align: center;
}

.empty-icon {
  font-size: 64px;
  color: #bdc3c7;
  margin-bottom: 16px;
}

.empty-text {
    color: #7f8c8d;
    font-size: 1rem;
  }

  /* 子类别信息卡片样式 */
  .subcategory-info-card {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    border-radius: 12px;
    margin-bottom: 16px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  }

  .subcategory-info-content {
    padding: 16px;
  }

  .subcategory-details {
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
/* 药品类型名字体 */
  .subcategory-title-large {
    font-size: 2rem;
    font-weight: 700;
    margin: 0;
  }
/* 药品类型描述字体 */
  .subcategory-description {
    font-size: 1.3rem;
    opacity: 0.9;
    margin: 0;
    line-height: 1.4;
  }

  .subcategory-meta {
    display: flex;
    align-items: center;
    gap: 16px;
    margin-top: 4px;
  }

  .drug-count {
    background-color: rgba(255, 255, 255, 0.2);
    padding: 4px 12px;
    border-radius: 16px;
    font-size: 0.85rem;
    font-weight: 500;
  }

  /* 搜索排序区域样式 */
  .search-sort-container {
    background-color: white;
    border-radius: 12px;
    padding: 12px 16px;
    margin-bottom: 16px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  }

  .search-container {
    padding: 0;
    margin-bottom: 12px;
  }

  .sort-options {
    border-top: 1px solid #f0f0f0;
    padding-top: 12px;
  }

  .custom-segment {
    --indicator-color: #667eea;
    width: 100%;
  }

  .segment-button {
    --color: #7f8c8d;
    --color-checked: #667eea;
    --background-checked: rgba(102, 126, 234, 0.1);
    font-weight: 500;
  }

/* 响应式设计 */
@media (max-width: 375px) {
  .search-container {
    padding: 8px 12px 0;
  }
  
  .container {
    padding: 12px;
  }
  
  .drug-item {
    padding: 10px 12px;
  }
  
  .drug-icon-small {
    width: 45px;
    height: 45px;
  }
  
  .drug-item-icon {
    font-size: 20px;
  }
  
  .drug-item-name {
    font-size: 1rem;
  }
  
  .drug-item-category {
    font-size: 0.85rem;
  }
  
  .drug-item-brief {
    font-size: 0.8rem;
  }
}

@media (min-width: 768px) {
  .container {
    max-width: 720px;
    margin: 0 auto;
  }
}

@media (min-width: 1024px) {
  .container {
    max-width: 960px;
  }
}
</style>