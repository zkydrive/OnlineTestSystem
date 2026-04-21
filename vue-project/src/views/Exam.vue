<template>
  <div class="exam">
    <h1>在线考试</h1>
    <div class="exam-info">
      <div class="exam-timer">
        <span>考试时间：{{ formatTime(remainingTime) }}</span>
      </div>
      <div class="exam-progress">
        <span>进度：{{ currentQuestionIndex + 1 }} / {{ questions.length }}</span>
      </div>
    </div>
    
    <div v-if="currentQuestion" class="question-container">
      <div class="question-header">
        <h2>第 {{ currentQuestionIndex + 1 }} 题</h2>
        <div class="question-type">
          {{ getQuestionTypeLabel(currentQuestion.type) }}
        </div>
      </div>
      
      <div class="question-content">
        {{ currentQuestion.content }}
      </div>
      
      <div class="question-options">
        <!-- 单选题和多选题选项 -->
        <div v-if="currentQuestion.type === 'single' || currentQuestion.type === 'multiple'">
          <div 
            v-for="(option, index) in currentQuestion.options" 
            :key="index"
            class="option-item"
            :class="{ selected: userAnswers[currentQuestion.id]?.includes(index) }"
            @click="selectOption(index)"
          >
            <span class="option-label">{{ String.fromCharCode(65 + index) }}</span>
            <span class="option-text">{{ option.text }}</span>
          </div>
        </div>
        
        <!-- 判断题选项 -->
        <div v-else-if="currentQuestion.type === 'judgment'" class="judgment-options">
          <div 
            class="option-item" 
            :class="{ selected: userAnswers[currentQuestion.id] === 'true' }"
            @click="selectJudgmentOption('true')"
          >
            <span class="option-text">正确</span>
          </div>
          <div 
            class="option-item" 
            :class="{ selected: userAnswers[currentQuestion.id] === 'false' }"
            @click="selectJudgmentOption('false')"
          >
            <span class="option-text">错误</span>
          </div>
        </div>
        
        <!-- 填空题 -->
        <div v-else-if="currentQuestion.type === 'fill'" class="fill-options">
          <input 
            type="text" 
            v-model="userAnswers[currentQuestion.id]" 
            placeholder="请输入答案"
            class="fill-input"
          />
        </div>
        
        <!-- 连线题 -->
        <div v-else-if="currentQuestion.type === 'match'" class="match-options">
          <div v-for="(pair, index) in currentQuestion.matches" :key="index" class="match-pair">
            <span class="match-left">{{ pair.left }}</span>
            <span class="match-arrow">→</span>
            <select 
              :value="getMatchAnswer(index)"
              @change="setMatchAnswer(index, $event.target.value)"
              class="match-select"
            >
              <option value="">请选择</option>
              <option 
                v-for="(matchOption, optionIndex) in currentQuestion.matches" 
                :key="optionIndex"
                :value="matchOption.right"
              >
                {{ matchOption.right }}
              </option>
            </select>
          </div>
        </div>
      </div>
      
      <div class="question-navigation">
        <button 
          @click="prevQuestion"
          :disabled="currentQuestionIndex === 0"
          class="nav-btn"
        >
          上一题
        </button>
        <button 
          @click="nextQuestion"
          :disabled="currentQuestionIndex === questions.length - 1"
          class="nav-btn"
        >
          下一题
        </button>
        <button @click="submitExam" class="submit-btn">
          提交试卷
        </button>
      </div>
    </div>
    
    <div v-else class="loading-state">
      加载中...
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { useRouter } from 'vue-router';

const router = useRouter();

// 从localStorage获取题目数据
const loadQuestions = () => {
  const savedQuestions = localStorage.getItem('examQuestions');
  if (savedQuestions) {
    return JSON.parse(savedQuestions);
  }
  // 默认题目数据
  return [
    {
      id: 1,
      type: 'single',
      content: 'Vue 3 的核心特性是什么？',
      options: [
        { text: 'Composition API', isCorrect: true },
        { text: 'Options API', isCorrect: false },
        { text: 'Mixin', isCorrect: false },
        { text: 'Filter', isCorrect: false }
      ]
    },
    {
      id: 2,
      type: 'multiple',
      content: '以下哪些是前端框架？',
      options: [
        { text: 'Vue', isCorrect: true },
        { text: 'React', isCorrect: true },
        { text: 'Angular', isCorrect: true },
        { text: 'Node.js', isCorrect: false }
      ]
    },
    {
      id: 3,
      type: 'judgment',
      content: 'Vue 3 是由 Google 开发的。',
      correctAnswer: 'false'
    },
    {
      id: 4,
      type: 'single',
      content: 'Vue 3 中使用什么来创建响应式数据？',
      options: [
        { text: 'reactive', isCorrect: true },
        { text: 'ref', isCorrect: false },
        { text: 'computed', isCorrect: false },
        { text: 'watch', isCorrect: false }
      ]
    },
    {
      id: 5,
      type: 'multiple',
      content: '以下哪些是 Vue 3 的生命周期钩子？',
      options: [
        { text: 'onMounted', isCorrect: true },
        { text: 'onUpdated', isCorrect: true },
        { text: 'onUnmounted', isCorrect: true },
        { text: 'componentDidMount', isCorrect: false }
      ]
    }
  ];
};

// 题目数据
const questions = ref(loadQuestions());

// 当前题目索引
const currentQuestionIndex = ref(0);

// 用户答案
const userAnswers = ref({});

// 考试时间（10分钟）
const totalTime = ref(10 * 60);
const remainingTime = ref(totalTime.value);
let timer = null;

// 当前题目
const currentQuestion = computed(() => {
  return questions.value[currentQuestionIndex.value];
});

// 格式化时间
const formatTime = (seconds) => {
  const mins = Math.floor(seconds / 60);
  const secs = seconds % 60;
  return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
};

// 获取题目类型标签
const getQuestionTypeLabel = (type) => {
  const typeMap = {
    single: '单选题',
    multiple: '多选题',
    judgment: '判断题'
  };
  return typeMap[type] || '';
};

// 选择选项（单选和多选）
const selectOption = (index) => {
  const questionId = currentQuestion.value.id;
  const questionType = currentQuestion.value.type;
  
  if (questionType === 'single') {
    // 单选题只能选择一个选项
    userAnswers.value[questionId] = [index];
  } else if (questionType === 'multiple') {
    // 多选题可以选择多个选项
    if (!userAnswers.value[questionId]) {
      userAnswers.value[questionId] = [];
    }
    
    const optionIndex = userAnswers.value[questionId].indexOf(index);
    if (optionIndex === -1) {
      // 添加选项
      userAnswers.value[questionId].push(index);
    } else {
      // 移除选项
      userAnswers.value[questionId].splice(optionIndex, 1);
    }
  }
};

// 选择判断题选项
const selectJudgmentOption = (value) => {
  const questionId = currentQuestion.value.id;
  userAnswers.value[questionId] = value;
};

// 获取连线题答案
const getMatchAnswer = (index) => {
  const questionId = currentQuestion.value.id;
  if (!userAnswers.value[questionId]) {
    userAnswers.value[questionId] = {};
  }
  return userAnswers.value[questionId][index] || '';
};

// 设置连线题答案
const setMatchAnswer = (index, value) => {
  const questionId = currentQuestion.value.id;
  if (!userAnswers.value[questionId]) {
    userAnswers.value[questionId] = {};
  }
  userAnswers.value[questionId][index] = value;
};

// 上一题
const prevQuestion = () => {
  if (currentQuestionIndex.value > 0) {
    currentQuestionIndex.value--;
  }
};

// 下一题
const nextQuestion = () => {
  if (currentQuestionIndex.value < questions.value.length - 1) {
    currentQuestionIndex.value++;
  }
};

// 提交考试
const submitExam = () => {
  if (confirm('确定要提交试卷吗？提交后将无法修改答案。')) {
    // 停止计时器
    if (timer) {
      clearInterval(timer);
    }
    
    // 计算得分并生成成绩报告
    const result = calculateScore();
    
    // 跳转到成绩页面
    router.push({
      path: '/result',
      query: {
        score: result.score,
        total: result.total,
        wrongQuestions: JSON.stringify(result.wrongQuestions),
        userAnswers: JSON.stringify(userAnswers.value)
      }
    });
  }
};

// 计算得分
const calculateScore = () => {
  let score = 0;
  const total = questions.value.length;
  const wrongQuestions = [];
  
  questions.value.forEach(question => {
    const userAnswer = userAnswers.value[question.id];
    let isCorrect = false;
    
    if (question.type === 'single' || question.type === 'multiple') {
      // 检查选择题答案
      const correctOptions = question.options
        .map((option, index) => option.isCorrect ? index : null)
        .filter(index => index !== null);
      
      if (userAnswer && userAnswer.length === correctOptions.length) {
        isCorrect = userAnswer.every(index => correctOptions.includes(index));
      }
    } else if (question.type === 'judgment') {
      // 检查判断题答案
      isCorrect = userAnswer === question.correctAnswer;
    } else if (question.type === 'fill') {
      // 检查填空题答案
      isCorrect = userAnswer === question.correctAnswer;
    } else if (question.type === 'match') {
      // 检查连线题答案
      isCorrect = true;
      question.matches.forEach((pair, index) => {
        if (userAnswer && userAnswer[index] !== pair.right) {
          isCorrect = false;
        }
      });
    }
    
    if (isCorrect) {
      score++;
    } else {
      wrongQuestions.push(question);
    }
  });
  
  return {
    score,
    total,
    wrongQuestions
  };
};

// 初始化计时器
const startTimer = () => {
  timer = setInterval(() => {
    if (remainingTime.value > 0) {
      remainingTime.value--;
    } else {
      // 时间到，自动提交
      clearInterval(timer);
      submitExam();
    }
  }, 1000);
};

onMounted(() => {
  startTimer();
});

onUnmounted(() => {
  if (timer) {
    clearInterval(timer);
  }
});
</script>

<style scoped>
.exam {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
}

h1 {
  text-align: center;
  margin-bottom: 2rem;
  color: #333;
}

.exam-info {
  display: flex;
  justify-content: space-between;
  margin-bottom: 2rem;
  padding: 1rem;
  background-color: #f9f9f9;
  border-radius: 5px;
}

.exam-timer {
  font-size: 1.1rem;
  font-weight: bold;
  color: #f44336;
}

.exam-progress {
  font-size: 1.1rem;
  color: #555;
}

.question-container {
  background-color: #f9f9f9;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.question-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.question-header h2 {
  color: #333;
  font-size: 1.3rem;
}

.question-type {
  padding: 0.3rem 0.8rem;
  background-color: #4CAF50;
  color: white;
  border-radius: 15px;
  font-size: 0.9rem;
}

.question-content {
  font-size: 1.1rem;
  margin-bottom: 2rem;
  line-height: 1.5;
  color: #333;
}

.question-options {
  margin-bottom: 2rem;
}

.option-item {
  display: flex;
  align-items: center;
  padding: 1rem;
  margin-bottom: 1rem;
  background-color: white;
  border: 2px solid #ddd;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.3s;
}

.option-item:hover {
  border-color: #4CAF50;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.option-item.selected {
  border-color: #4CAF50;
  background-color: #f0f8f0;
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

.fill-input {
  width: 100%;
  padding: 0.8rem;
  border: 2px solid #ddd;
  border-radius: 5px;
  font-size: 1rem;
  transition: border-color 0.3s;
}

.fill-input:focus {
  outline: none;
  border-color: #4CAF50;
}

.match-options {
  margin-top: 1rem;
}

.match-pair {
  display: flex;
  align-items: center;
  margin-bottom: 1rem;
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

.match-select {
  flex: 1;
  padding: 0.5rem;
  border: 2px solid #ddd;
  border-radius: 5px;
  font-size: 1rem;
  transition: border-color 0.3s;
}

.match-select:focus {
  outline: none;
  border-color: #4CAF50;
}

.question-navigation {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav-btn {
  padding: 0.8rem 1.5rem;
  background-color: #f0f0f0;
  border: 1px solid #ddd;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.nav-btn:hover:not(:disabled) {
  background-color: #e0e0e0;
}

.nav-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.submit-btn {
  padding: 0.8rem 1.5rem;
  background-color: #f44336;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.submit-btn:hover {
  background-color: #da190b;
}

.loading-state {
  text-align: center;
  padding: 4rem;
  color: #888;
  font-size: 1.2rem;
}
</style>