<template>
  <div class="question-management">
    <h1>题目管理</h1>
    
    <!-- 题目类型选择 -->
    <div class="question-type-selector">
      <button 
        v-for="type in questionTypes" 
        :key="type.value"
        :class="{ active: selectedType === type.value }"
        @click="handleTypeChange(type.value)"
      >
        {{ type.label }}
      </button>
    </div>
    
    <!-- 题目表单 -->
    <div class="question-form">
      <h2>{{ selectedTypeLabel }}管理</h2>
      <div class="form-group">
        <label>题目内容</label>
        <textarea v-model="currentQuestion.content" placeholder="请输入题目内容"></textarea>
      </div>
      
      <!-- 选项输入（单选和多选） -->
      <div v-if="selectedType === 'single' || selectedType === 'multiple'" class="options-group">
        <label>选项</label>
        <div v-for="(option, index) in currentQuestion.options" :key="index" class="option-item">
          <input 
            type="text" 
            v-model="option.text" 
            placeholder="请输入选项内容"
          />
          <input 
            type="checkbox" 
            v-model="option.isCorrect" 
            :disabled="selectedType === 'single' && hasCorrectOption && !option.isCorrect"
          />
          <span>正确答案</span>
          <button @click="removeOption(index)" class="remove-option-btn">删除</button>
        </div>
        <button @click="addOption" class="add-option-btn">添加选项</button>
      </div>
      
      <!-- 判断题答案 -->
      <div v-else-if="selectedType === 'judgment'" class="judgment-answer">
        <label>正确答案</label>
        <select v-model="currentQuestion.correctAnswer">
          <option value="true">正确</option>
          <option value="false">错误</option>
        </select>
      </div>
      
      <!-- 填空题答案 -->
      <div v-else-if="selectedType === 'fill'" class="fill-answer">
        <label>正确答案</label>
        <input 
          type="text" 
          v-model="currentQuestion.correctAnswer" 
          placeholder="请输入正确答案"
        />
      </div>
      
      <!-- 连线题答案 -->
      <div v-else-if="selectedType === 'match'" class="match-answers">
        <label>连线题配对</label>
        <p class="match-description">请输入左右两侧的内容，系统会在考试时将左侧内容与右侧内容随机打乱供考生连线。</p>
        <div class="match-pairs-container">
          <div class="match-pairs-header">
            <div class="match-header-left">左侧内容</div>
            <div class="match-header-arrow"></div>
            <div class="match-header-right">右侧内容</div>
            <div class="match-header-action"></div>
          </div>
          <div v-for="(pair, index) in currentQuestion.matches" :key="index" class="match-pair">
            <input 
              type="text" 
              v-model="pair.left" 
              placeholder="例如：苹果"
              class="match-left"
            />
            <span class="match-arrow">→</span>
            <input 
              type="text" 
              v-model="pair.right" 
              placeholder="例如：水果"
              class="match-right"
            />
            <button @click="removeMatchPair(index)" class="remove-btn">删除</button>
          </div>
        </div>
        <button @click="addMatchPair" class="add-match-btn">添加配对</button>
      </div>
      
      <div class="form-actions">
        <button @click="saveQuestion" class="save-btn">保存题目</button>
        <button @click="resetForm" class="reset-btn">重置</button>
      </div>
    </div>
    
    <!-- 题目列表 -->
    <div class="question-list">
      <h2>题目列表</h2>
      <div v-if="filteredQuestions.length === 0" class="empty-state">
        暂无题目
      </div>
      <div v-else class="questions">
        <div 
          v-for="question in filteredQuestions" 
          :key="question.id"
          class="question-item"
        >
          <div class="question-content">
            <h3>{{ question.content }}</h3>
            <div v-if="question.type !== 'judgment' && question.type !== 'fill' && question.type !== 'match'" class="question-options">
              <div 
                v-for="(option, index) in question.options" 
                :key="index"
                class="question-option"
              >
                {{ String.fromCharCode(65 + index) }}. {{ option.text }}
                <span v-if="option.isCorrect" class="correct-mark">✓</span>
              </div>
            </div>
            <div v-else-if="question.type === 'fill'" class="question-fill">
              正确答案: {{ question.correctAnswer }}
            </div>
            <div v-else-if="question.type === 'match'" class="question-match">
              <div class="match-title">连线配对：</div>
              <div class="match-pairs-list">
                <div v-for="(pair, index) in question.matches" :key="index" class="match-item">
                  <span class="match-left-text">{{ pair.left }}</span>
                  <span class="match-arrow">→</span>
                  <span class="match-right-text">{{ pair.right }}</span>
                </div>
              </div>
            </div>
            <div v-else class="question-judgment">
              正确答案: {{ question.correctAnswer === 'true' ? '正确' : '错误' }}
            </div>
          </div>
          <div class="question-actions">
            <button @click="editQuestion(question)" class="edit-btn">编辑</button>
            <button @click="deleteQuestion(question.id)" class="delete-btn">删除</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue';

// 题目类型
const questionTypes = [
  { label: '单选题', value: 'single' },
  { label: '多选题', value: 'multiple' },
  { label: '判断题', value: 'judgment' },
  { label: '填空题', value: 'fill' },
  { label: '连线题', value: 'match' }
];

// 选中的题目类型
const selectedType = ref('single');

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
      type: 'match',
      content: '请将下列词语与对应的类型进行连线',
      matches: [
        { left: 'Vue', right: '前端框架' },
        { left: 'Python', right: '编程语言' },
        { left: 'MongoDB', right: '数据库' }
      ]
    }
  ];
};

// 保存题目数据到localStorage
const saveQuestionsToStorage = (questions) => {
  localStorage.setItem('examQuestions', JSON.stringify(questions));
};

// 题目数据
const questions = ref(loadQuestions());

// 监听questions变化，自动保存到localStorage
watch(questions, (newQuestions) => {
  saveQuestionsToStorage(newQuestions);
}, { deep: true });

// 获取默认表单数据
const getDefaultFormData = (type) => {
  if (type === 'single' || type === 'multiple') {
    return {
      id: null,
      type: type,
      content: '',
      options: [
        { text: '', isCorrect: false },
        { text: '', isCorrect: false }
      ]
    };
  } else if (type === 'judgment') {
    return {
      id: null,
      type: type,
      content: '',
      correctAnswer: 'true'
    };
  } else if (type === 'fill') {
    return {
      id: null,
      type: type,
      content: '',
      correctAnswer: ''
    };
  } else if (type === 'match') {
    return {
      id: null,
      type: type,
      content: '',
      matches: [
        { left: '', right: '' },
        { left: '', right: '' }
      ]
    };
  }
  return {};
};

// 当前编辑的题目
const currentQuestion = ref(getDefaultFormData('single'));

// 监听类型变化，重置表单
const handleTypeChange = (type) => {
  selectedType.value = type;
  resetForm();
};

// 计算属性：选中的题目类型标签
const selectedTypeLabel = computed(() => {
  const type = questionTypes.find(t => t.value === selectedType.value);
  return type ? type.label : '';
});

// 计算属性：过滤后的题目列表
const filteredQuestions = computed(() => {
  return questions.value.filter(q => q.type === selectedType.value);
});

// 计算属性：是否已有正确选项（单选）
const hasCorrectOption = computed(() => {
  return currentQuestion.value.options?.some(option => option.isCorrect) || false;
});

// 添加选项
const addOption = () => {
  currentQuestion.value.options.push({ text: '', isCorrect: false });
};

// 删除选项
const removeOption = (index) => {
  if (currentQuestion.value.options.length > 2) {
    currentQuestion.value.options.splice(index, 1);
  }
};

// 添加配对
const addMatchPair = () => {
  currentQuestion.value.matches.push({ left: '', right: '' });
};

// 删除配对
const removeMatchPair = (index) => {
  if (currentQuestion.value.matches.length > 2) {
    currentQuestion.value.matches.splice(index, 1);
  }
};

// 保存题目
const saveQuestion = () => {
  if (!currentQuestion.value.content) {
    alert('请输入题目内容');
    return;
  }
  
  if (selectedType.value === 'single' || selectedType.value === 'multiple') {
    const hasValidOptions = currentQuestion.value.options.every(option => option.text);
    const hasCorrectOptions = currentQuestion.value.options.some(option => option.isCorrect);
    
    if (!hasValidOptions) {
      alert('请填写所有选项');
      return;
    }
    
    if (!hasCorrectOptions) {
      alert('请设置正确答案');
      return;
    }
  } else if (selectedType.value === 'fill') {
    if (!currentQuestion.value.correctAnswer) {
      alert('请输入正确答案');
      return;
    }
  } else if (selectedType.value === 'match') {
    if (!currentQuestion.value.matches || currentQuestion.value.matches.length === 0) {
      alert('请至少添加一个配对');
      return;
    }
    const hasValidMatches = currentQuestion.value.matches.every(pair => pair.left && pair.right);
    if (!hasValidMatches) {
      alert('请填写所有配对内容');
      return;
    }
  }
  
  if (currentQuestion.value.id) {
    // 更新题目
    const index = questions.value.findIndex(q => q.id === currentQuestion.value.id);
    if (index !== -1) {
      questions.value[index] = { ...currentQuestion.value };
    }
  } else {
    // 新增题目
    const newQuestion = {
      ...currentQuestion.value,
      id: Date.now()
    };
    questions.value.push(newQuestion);
  }
  
  resetForm();
  alert('保存成功！');
};

// 重置表单
const resetForm = () => {
  currentQuestion.value = getDefaultFormData(selectedType.value);
};

// 编辑题目
const editQuestion = (question) => {
  currentQuestion.value = JSON.parse(JSON.stringify(question));
  selectedType.value = question.type;
};

// 删除题目
const deleteQuestion = (id) => {
  if (confirm('确定要删除这道题目吗？')) {
    questions.value = questions.value.filter(q => q.id !== id);
  }
};
</script>

<style scoped>
.question-management {
  max-width: 1000px;
  margin: 0 auto;
  padding: 2rem;
}

h1 {
  text-align: center;
  margin-bottom: 2rem;
  color: #333;
}

.question-type-selector {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
  justify-content: center;
  flex-wrap: wrap;
}

.question-type-selector button {
  padding: 0.8rem 1.5rem;
  border: 1px solid #ddd;
  background-color: #f5f5f5;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.3s;
}

.question-type-selector button.active {
  background-color: #4CAF50;
  color: white;
  border-color: #4CAF50;
}

.question-form {
  background-color: #f9f9f9;
  padding: 2rem;
  border-radius: 10px;
  margin-bottom: 2rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.question-form h2 {
  margin-bottom: 1.5rem;
  color: #333;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: bold;
  color: #555;
}

.form-group textarea {
  width: 100%;
  padding: 0.8rem;
  border: 1px solid #ddd;
  border-radius: 5px;
  resize: vertical;
  min-height: 100px;
  font-family: inherit;
}

.options-group {
  margin-bottom: 1.5rem;
}

.options-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: bold;
  color: #555;
}

.option-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.8rem;
}

.option-item input[type="text"] {
  flex: 1;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 5px;
}

.remove-option-btn {
  padding: 0.3rem 0.8rem;
  background-color: #f44336;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.add-option-btn {
  padding: 0.5rem 1rem;
  background-color: #f0f0f0;
  border: 1px solid #ddd;
  border-radius: 5px;
  cursor: pointer;
  margin-top: 0.5rem;
}

.judgment-answer {
  margin-bottom: 1.5rem;
}

.judgment-answer label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: bold;
  color: #555;
}

.judgment-answer select {
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 5px;
  min-width: 150px;
}

.fill-answer input {
  width: 100%;
  padding: 0.8rem;
  border: 1px solid #ddd;
  border-radius: 5px;
}

.match-answers {
  margin-bottom: 1.5rem;
}

.match-answers label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: bold;
  color: #555;
  font-size: 1.1rem;
}

.match-description {
  font-size: 0.9rem;
  color: #666;
  margin-bottom: 1rem;
  padding: 0.5rem;
  background-color: #f5f5f5;
  border-left: 3px solid #4CAF50;
  border-radius: 0 5px 5px 0;
}

.match-pairs-container {
  border: 1px solid #ddd;
  border-radius: 5px;
  overflow: hidden;
  margin-bottom: 1rem;
}

.match-pairs-header {
  display: flex;
  background-color: #f0f0f0;
  padding: 0.8rem;
  font-weight: bold;
  color: #333;
  border-bottom: 1px solid #ddd;
}

.match-header-left,
.match-header-right {
  flex: 1;
}

.match-header-arrow {
  width: 40px;
  text-align: center;
}

.match-header-action {
  width: 80px;
  text-align: center;
}

.match-pair {
  display: flex;
  align-items: center;
  padding: 0.8rem;
  border-bottom: 1px solid #f0f0f0;
  gap: 0.5rem;
}

.match-pair:last-child {
  border-bottom: none;
}

.match-left,
.match-right {
  flex: 1;
  padding: 0.6rem;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 0.9rem;
}

.match-arrow {
  width: 40px;
  text-align: center;
  font-weight: bold;
  color: #555;
}

.remove-btn {
  width: 80px;
  padding: 0.4rem 0.6rem;
  background-color: #f44336;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 0.8rem;
  transition: background-color 0.3s;
}

.remove-btn:hover {
  background-color: #da190b;
}

.add-match-btn {
  padding: 0.6rem 1.2rem;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: background-color 0.3s;
}

.add-match-btn:hover {
  background-color: #45a049;
}

.form-actions {
  display: flex;
  gap: 1rem;
  margin-top: 2rem;
}

.save-btn {
  padding: 0.8rem 1.5rem;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.save-btn:hover {
  background-color: #45a049;
}

.reset-btn {
  padding: 0.8rem 1.5rem;
  background-color: #f0f0f0;
  border: 1px solid #ddd;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.reset-btn:hover {
  background-color: #e0e0e0;
}

.question-list {
  background-color: #f9f9f9;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.question-list h2 {
  margin-bottom: 1.5rem;
  color: #333;
}

.empty-state {
  text-align: center;
  padding: 2rem;
  color: #888;
}

.question-item {
  background-color: white;
  padding: 1.5rem;
  border-radius: 5px;
  margin-bottom: 1rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.question-content {
  flex: 1;
}

.question-content h3 {
  margin-bottom: 1rem;
  color: #333;
  font-size: 1.1rem;
}

.question-options {
  margin-left: 1.5rem;
}

.question-option {
  margin-bottom: 0.5rem;
  position: relative;
  padding-left: 1.5rem;
}

.correct-mark {
  color: #4CAF50;
  font-weight: bold;
  margin-left: 0.5rem;
}

.question-judgment {
  margin-top: 0.5rem;
  color: #555;
}

.question-fill {
  margin-top: 0.5rem;
  color: #555;
}

.question-match {
  margin-top: 0.5rem;
  color: #555;
}

.match-title {
  font-weight: bold;
  margin-bottom: 0.3rem;
  color: #333;
}

.match-pairs-list {
  background-color: #f9f9f9;
  padding: 0.8rem;
  border-radius: 5px;
  border-left: 3px solid #4CAF50;
}

.match-item {
  display: flex;
  align-items: center;
  margin-bottom: 0.5rem;
  padding: 0.3rem 0;
  border-bottom: 1px solid #f0f0f0;
}

.match-item:last-child {
  border-bottom: none;
  margin-bottom: 0;
}

.match-left-text {
  flex: 1;
  font-weight: 500;
}

.match-arrow {
  margin: 0 0.5rem;
  color: #4CAF50;
  font-weight: bold;
}

.match-right-text {
  flex: 1;
  color: #666;
}

.question-actions {
  display: flex;
  gap: 0.5rem;
  flex-shrink: 0;
}

.edit-btn {
  padding: 0.5rem 1rem;
  background-color: #2196F3;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.edit-btn:hover {
  background-color: #0b7dda;
}

.delete-btn {
  padding: 0.5rem 1rem;
  background-color: #f44336;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.delete-btn:hover {
  background-color: #da190b;
}
</style>