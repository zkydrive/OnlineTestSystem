<template>
  <div class="result">
    <h1>考试成绩</h1>
    
    <div class="score-card">
      <div class="score-display">
        <div class="score-number">{{ score }}</div>
        <div class="score-info">
          <span class="score-label">得分</span>
          <span class="score-total">/{{ total }}</span>
        </div>
      </div>
      <div class="score-percentage">
        {{ percentage }}%
      </div>
    </div>
    
    <div class="result-stats">
      <div class="stat-item">
        <span class="stat-label">总题目数</span>
        <span class="stat-value">{{ total }}</span>
      </div>
      <div class="stat-item">
        <span class="stat-label">正确题目</span>
        <span class="stat-value correct">{{ correctCount }}</span>
      </div>
      <div class="stat-item">
        <span class="stat-label">错误题目</span>
        <span class="stat-value wrong">{{ wrongCount }}</span>
      </div>
    </div>
    
    <div v-if="wrongQuestions.length > 0" class="wrong-questions">
      <h2>错题分析</h2>
      <div 
        v-for="(question, index) in wrongQuestions" 
        :key="question.id"
        class="wrong-question-item"
      >
        <div class="question-header">
          <h3>第 {{ index + 1 }} 题</h3>
          <div class="question-type">
            {{ getQuestionTypeLabel(question.type) }}
          </div>
        </div>
        
        <div class="question-content">
          {{ question.content }}
        </div>
        
        <div class="question-options">
          <!-- 单选题和多选题选项 -->
          <div v-if="question.type === 'single' || question.type === 'multiple'">
            <div 
              v-for="(option, optionIndex) in question.options" 
              :key="optionIndex"
              class="option-item"
              :class="{
                'correct': option.isCorrect,
                'user-selected': userAnswers[question.id]?.includes(optionIndex)
              }"
            >
              <span class="option-label">{{ String.fromCharCode(65 + optionIndex) }}</span>
              <span class="option-text">{{ option.text }}</span>
              <span v-if="option.isCorrect" class="option-mark correct-mark">✓ 正确答案</span>
              <span v-else-if="userAnswers[question.id]?.includes(optionIndex)" class="option-mark wrong-mark">✗ 你的答案</span>
            </div>
          </div>
          
          <!-- 判断题选项 -->
          <div v-else-if="question.type === 'judgment'" class="judgment-options">
            <div 
              class="option-item"
              :class="{
                'correct': question.correctAnswer === 'true',
                'user-selected': userAnswers[question.id] === 'true'
              }"
            >
              <span class="option-text">正确</span>
              <span v-if="question.correctAnswer === 'true'" class="option-mark correct-mark">✓ 正确答案</span>
              <span v-else-if="userAnswers[question.id] === 'true'" class="option-mark wrong-mark">✗ 你的答案</span>
            </div>
            <div 
              class="option-item"
              :class="{
                'correct': question.correctAnswer === 'false',
                'user-selected': userAnswers[question.id] === 'false'
              }"
            >
              <span class="option-text">错误</span>
              <span v-if="question.correctAnswer === 'false'" class="option-mark correct-mark">✓ 正确答案</span>
              <span v-else-if="userAnswers[question.id] === 'false'" class="option-mark wrong-mark">✗ 你的答案</span>
            </div>
          </div>
          
          <!-- 填空题 -->
          <div v-else-if="question.type === 'fill'" class="fill-options">
            <div class="fill-answer">
              <span class="answer-label">你的答案：</span>
              <span class="user-answer">{{ userAnswers[question.id] || '未作答' }}</span>
            </div>
            <div class="fill-answer">
              <span class="answer-label">正确答案：</span>
              <span class="correct-answer">{{ question.correctAnswer }}</span>
            </div>
          </div>
          
          <!-- 连线题 -->
          <div v-else-if="question.type === 'match'" class="match-options">
            <div v-for="(pair, index) in question.matches" :key="index" class="match-pair">
              <span class="match-left">{{ pair.left }}</span>
              <span class="match-arrow">→</span>
              <span class="match-right">
                <span v-if="userAnswers[question.id] && userAnswers[question.id][index]" class="user-answer">
                  {{ userAnswers[question.id][index] }}
                  <span v-if="userAnswers[question.id][index] !== pair.right" class="wrong-mark">✗</span>
                </span>
                <span v-else class="user-answer">未作答</span>
                <span class="correct-answer"> (正确答案: {{ pair.right }})</span>
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
    
    <div v-else class="no-wrong-questions">
      <h2>太棒了！</h2>
      <p>你没有答错任何题目，继续保持！</p>
    </div>
    
    <div class="result-actions">
      <router-link to="/" class="action-btn home-btn">返回首页</router-link>
      <router-link to="/exam" class="action-btn retry-btn">重新考试</router-link>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { useRoute } from 'vue-router';

const route = useRoute();

// 从路由参数中获取数据
const score = ref(0);
const total = ref(0);
const wrongQuestions = ref([]);
const userAnswers = ref({});

// 计算属性：百分比
const percentage = computed(() => {
  if (total.value === 0) return 0;
  return Math.round((score.value / total.value) * 100);
});

// 计算属性：正确题目数
const correctCount = computed(() => {
  return score.value;
});

// 计算属性：错误题目数
const wrongCount = computed(() => {
  return total.value - score.value;
});

// 获取题目类型标签
const getQuestionTypeLabel = (type) => {
  const typeMap = {
    single: '单选题',
    multiple: '多选题',
    judgment: '判断题',
    fill: '填空题',
    match: '连线题'
  };
  return typeMap[type] || '';
};

onMounted(() => {
  // 解析路由参数
  score.value = parseInt(route.query.score) || 0;
  total.value = parseInt(route.query.total) || 0;
  
  try {
    wrongQuestions.value = JSON.parse(route.query.wrongQuestions || '[]');
    userAnswers.value = JSON.parse(route.query.userAnswers || '{}');
  } catch (e) {
    console.error('解析数据失败:', e);
  }
});
</script>

<style scoped>
.result {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
}

h1 {
  text-align: center;
  margin-bottom: 2rem;
  color: #333;
}

.score-card {
  background-color: #f9f9f9;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  text-align: center;
  margin-bottom: 2rem;
}

.score-display {
  display: flex;
  align-items: baseline;
  justify-content: center;
  margin-bottom: 1rem;
}

.score-number {
  font-size: 4rem;
  font-weight: bold;
  color: #4CAF50;
  margin-right: 0.5rem;
}

.score-info {
  font-size: 1.5rem;
  color: #555;
}

.score-total {
  font-size: 1.2rem;
  color: #888;
}

.score-percentage {
  font-size: 2rem;
  font-weight: bold;
  color: #333;
}

.result-stats {
  display: flex;
  justify-content: space-around;
  margin-bottom: 2rem;
  padding: 1.5rem;
  background-color: #f9f9f9;
  border-radius: 10px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.stat-item {
  text-align: center;
}

.stat-label {
  display: block;
  font-size: 1rem;
  color: #555;
  margin-bottom: 0.5rem;
}

.stat-value {
  display: block;
  font-size: 1.5rem;
  font-weight: bold;
}

.stat-value.correct {
  color: #4CAF50;
}

.stat-value.wrong {
  color: #f44336;
}

.wrong-questions {
  margin-bottom: 2rem;
}

.wrong-questions h2 {
  margin-bottom: 1.5rem;
  color: #333;
}

.wrong-question-item {
  background-color: #f9f9f9;
  padding: 1.5rem;
  border-radius: 10px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  margin-bottom: 1.5rem;
}

.question-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.question-header h3 {
  color: #333;
  font-size: 1.1rem;
}

.question-type {
  padding: 0.3rem 0.8rem;
  background-color: #f44336;
  color: white;
  border-radius: 15px;
  font-size: 0.9rem;
}

.question-content {
  font-size: 1.1rem;
  margin-bottom: 1rem;
  line-height: 1.5;
  color: #333;
}

.question-options {
  margin-top: 1rem;
}

.option-item {
  display: flex;
  align-items: center;
  padding: 0.8rem;
  margin-bottom: 0.5rem;
  background-color: white;
  border: 2px solid #ddd;
  border-radius: 5px;
  transition: all 0.3s;
}

.option-item.correct {
  border-color: #4CAF50;
  background-color: #f0f8f0;
}

.option-item.user-selected {
  border-color: #f44336;
  background-color: #fff0f0;
}

.option-label {
  display: inline-block;
  width: 24px;
  height: 24px;
  line-height: 24px;
  text-align: center;
  background-color: #f0f0f0;
  border-radius: 50%;
  margin-right: 1rem;
  font-weight: bold;
  color: #555;
}

.option-text {
  flex: 1;
  color: #333;
}

.option-mark {
  font-size: 0.9rem;
  font-weight: bold;
}

.correct-mark {
  color: #4CAF50;
}

.wrong-mark {
  color: #f44336;
}

.judgment-options {
  display: flex;
  gap: 1rem;
}

.judgment-options .option-item {
  flex: 1;
  justify-content: center;
}

.fill-options {
  margin-top: 1rem;
}

.fill-answer {
  margin-bottom: 0.5rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.answer-label {
  font-weight: bold;
  color: #555;
  min-width: 100px;
}

.user-answer {
  color: #f44336;
  font-weight: bold;
}

.correct-answer {
  color: #4CAF50;
  font-weight: bold;
}

.match-options {
  margin-top: 1rem;
}

.match-pair {
  display: flex;
  align-items: center;
  margin-bottom: 0.5rem;
  gap: 1rem;
}

.match-left {
  flex: 1;
  font-weight: bold;
  color: #333;
}

.match-arrow {
  font-weight: bold;
  color: #555;
}

.match-right {
  flex: 1;
  color: #333;
}

.no-wrong-questions {
  text-align: center;
  padding: 3rem;
  background-color: #f9f9f9;
  border-radius: 10px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  margin-bottom: 2rem;
}

.no-wrong-questions h2 {
  color: #4CAF50;
  margin-bottom: 1rem;
}

.no-wrong-questions p {
  color: #555;
  font-size: 1.1rem;
}

.result-actions {
  display: flex;
  justify-content: center;
  gap: 2rem;
  margin-top: 2rem;
}

.action-btn {
  padding: 1rem 2rem;
  border: none;
  border-radius: 5px;
  font-size: 1.1rem;
  font-weight: bold;
  text-decoration: none;
  transition: background-color 0.3s;
  cursor: pointer;
}

.home-btn {
  background-color: #f0f0f0;
  color: #333;
}

.home-btn:hover {
  background-color: #e0e0e0;
}

.retry-btn {
  background-color: #4CAF50;
  color: white;
}

.retry-btn:hover {
  background-color: #45a049;
}
</style>