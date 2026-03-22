<script setup lang="ts">
import { ref, computed, onMounted, nextTick } from 'vue';
import { 
  ArrowRight, 
  ArrowUp, 
  ArrowDown, 
  Trash2, 
  Layers, 
  ListOrdered, 
  Info,
  Plus,
  Minus,
  BarChart2,
  Play,
  Square,
  RefreshCw
} from 'lucide-vue-next';

type Mode = 'stack' | 'queue' | 'sorting';
type Algorithm = 'bubble' | 'selection' | 'insertion';

interface Item {
  id: string;
  value: string;
}

interface SortItem {
  id: number;
  value: number;
  status: 'default' | 'comparing' | 'swapping' | 'sorted';
}

const items = ref<Item[]>([]);
const sortItems = ref<SortItem[]>([]);
const inputValue = ref("");
const mode = ref<Mode>('stack');
const lastAction = ref<string | null>(null);
const highlightedId = ref<string | null>(null);
const inputRef = ref<HTMLInputElement | null>(null);
const MAX_SIZE = 8;

// Sorting specific state
const isSorting = ref(false);
const currentAlgorithm = ref<Algorithm>('bubble');
const sortSpeed = ref(400);
const isPaused = ref(false);
const sortGenerator = ref<Generator | null>(null);
const currentPseudoLine = ref(-1);

const algorithms = {
  bubble: {
    name: '冒泡排序',
    description: '重复地走访过要排序的数列，一次比较两个元素，如果它们的顺序错误就把它们交换过来。',
    code: [
      'for i from 0 to n-1:',
      '  for j from 0 to n-i-1:',
      '    if arr[j] > arr[j+1]:',
      '      swap(arr[j], arr[j+1])',
      '    end if',
      '  end for',
      'end for'
    ]
  },
  selection: {
    name: '选择排序',
    description: '首先在未排序序列中找到最小元素，存放到起始位置，然后，再从剩余元素中继续寻找最小元素，放到已排序序列的末尾。',
    code: [
      'for i from 0 to n-1:',
      '  minIdx = i',
      '  for j from i+1 to n:',
      '    if arr[j] < arr[minIdx]:',
      '      minIdx = j',
      '    end if',
      '  end for',
      '  swap(arr[i], arr[minIdx])',
      'end for'
    ]
  },
  insertion: {
    name: '插入排序',
    description: '通过构建有序序列，对于未排序数据，在已排序序列中从后向前扫描，找到相应位置并插入。',
    code: [
      'for i from 1 to n:',
      '  key = arr[i]',
      '  j = i - 1',
      '  while j >= 0 and arr[j] > key:',
      '    arr[j+1] = arr[j]',
      '    j = j - 1',
      '  end while',
      '  arr[j+1] = key',
      'end for'
    ]
  }
};

const generateRandomSortItems = () => {
  const newItems: SortItem[] = [];
  for (let i = 0; i < 8; i++) {
    newItems.push({
      id: i,
      value: Math.floor(Math.random() * 90) + 10,
      status: 'default'
    });
  }
  sortItems.value = newItems;
  lastAction.value = "已生成随机数列。";
  isSorting.value = false;
  if (sortInterval.value) {
    clearInterval(sortInterval.value);
    sortInterval.value = null;
  }
};

function* bubbleSortGen() {
  const n = sortItems.value.length;
  currentPseudoLine.value = 0;
  yield;
  for (let i = 0; i < n - 1; i++) {
    currentPseudoLine.value = 1;
    yield;
    for (let j = 0; j < n - i - 1; j++) {
      currentPseudoLine.value = 2;
      sortItems.value.forEach((item, idx) => { if (item.status !== 'sorted') item.status = 'default'; });
      sortItems.value[j].status = 'comparing';
      sortItems.value[j+1].status = 'comparing';
      lastAction.value = `比较 ${sortItems.value[j].value} 和 ${sortItems.value[j+1].value}`;
      yield;

      if (sortItems.value[j].value > sortItems.value[j+1].value) {
        currentPseudoLine.value = 3;
        sortItems.value[j].status = 'swapping';
        sortItems.value[j+1].status = 'swapping';
        lastAction.value = `交换 ${sortItems.value[j].value} 和 ${sortItems.value[j+1].value}`;
        yield;
        
        const temp = { ...sortItems.value[j] };
        sortItems.value[j] = { ...sortItems.value[j+1] };
        sortItems.value[j+1] = temp;
        yield;
      }
      sortItems.value[j].status = 'default';
      sortItems.value[j+1].status = 'default';
    }
    sortItems.value[n - i - 1].status = 'sorted';
  }
  sortItems.value[0].status = 'sorted';
  currentPseudoLine.value = -1;
  lastAction.value = "冒泡排序完成！";
}

function* selectionSortGen() {
  const n = sortItems.value.length;
  currentPseudoLine.value = 0;
  yield;
  for (let i = 0; i < n - 1; i++) {
    currentPseudoLine.value = 1;
    let minIdx = i;
    sortItems.value[i].status = 'comparing';
    yield;
    
    for (let j = i + 1; j < n; j++) {
      currentPseudoLine.value = 2;
      sortItems.value.forEach((item, idx) => { if (item.status !== 'sorted' && idx !== minIdx) item.status = 'default'; });
      sortItems.value[j].status = 'comparing';
      lastAction.value = `寻找最小值: 比较 ${sortItems.value[minIdx].value} 和 ${sortItems.value[j].value}`;
      yield;

      currentPseudoLine.value = 3;
      if (sortItems.value[j].value < sortItems.value[minIdx].value) {
        currentPseudoLine.value = 4;
        if (minIdx !== i) sortItems.value[minIdx].status = 'default';
        minIdx = j;
        sortItems.value[minIdx].status = 'swapping';
        lastAction.value = `发现更小值: ${sortItems.value[minIdx].value}`;
        yield;
      } else {
        sortItems.value[j].status = 'default';
      }
    }

    currentPseudoLine.value = 7;
    if (minIdx !== i) {
      lastAction.value = `交换 ${sortItems.value[i].value} 和 ${sortItems.value[minIdx].value}`;
      sortItems.value[i].status = 'swapping';
      sortItems.value[minIdx].status = 'swapping';
      yield;
      
      const temp = { ...sortItems.value[i] };
      sortItems.value[i] = { ...sortItems.value[minIdx] };
      sortItems.value[minIdx] = temp;
      yield;
    }
    sortItems.value[i].status = 'sorted';
  }
  sortItems.value[n-1].status = 'sorted';
  currentPseudoLine.value = -1;
  lastAction.value = "选择排序完成！";
}

function* insertionSortGen() {
  const n = sortItems.value.length;
  sortItems.value[0].status = 'sorted';
  currentPseudoLine.value = 0;
  yield;
  
  for (let i = 1; i < n; i++) {
    currentPseudoLine.value = 1;
    let key = { ...sortItems.value[i] };
    let j = i - 1;
    sortItems.value[i].status = 'comparing';
    lastAction.value = `准备插入 ${key.value}`;
    yield;

    currentPseudoLine.value = 2;
    yield;
    while (j >= 0 && sortItems.value[j].value > key.value) {
      currentPseudoLine.value = 3;
      sortItems.value[j].status = 'swapping';
      lastAction.value = `${sortItems.value[j].value} 大于 ${key.value}，后移`;
      yield;
      
      currentPseudoLine.value = 4;
      sortItems.value[j+1] = { ...sortItems.value[j] };
      sortItems.value[j].status = 'sorted';
      j = j - 1;
      yield;
    }
    
    currentPseudoLine.value = 7;
    sortItems.value[j+1] = key;
    sortItems.value[j+1].status = 'sorted';
    lastAction.value = `将 ${key.value} 插入到位置 ${j+1}`;
    yield;
    
    for(let k=0; k<=i; k++) sortItems.value[k].status = 'sorted';
  }
  currentPseudoLine.value = -1;
  lastAction.value = "插入排序完成！";
}

const runSort = async () => {
  while (isSorting.value && !isPaused.value) {
    const { done } = sortGenerator.value?.next() || { done: true };
    if (done) {
      isSorting.value = false;
      break;
    }
    await new Promise(resolve => setTimeout(resolve, sortSpeed.value));
  }
};

const startSorting = () => {
  if (isSorting.value) {
    isPaused.value = false;
    runSort();
    return;
  }
  
  isSorting.value = true;
  isPaused.value = false;
  sortItems.value.forEach(item => item.status = 'default');
  
  if (currentAlgorithm.value === 'bubble') sortGenerator.value = bubbleSortGen();
  else if (currentAlgorithm.value === 'selection') sortGenerator.value = selectionSortGen();
  else if (currentAlgorithm.value === 'insertion') sortGenerator.value = insertionSortGen();
  
  runSort();
};

const nextStep = () => {
  if (!isSorting.value) {
    isSorting.value = true;
    isPaused.value = true;
    sortItems.value.forEach(item => item.status = 'default');
    if (currentAlgorithm.value === 'bubble') sortGenerator.value = bubbleSortGen();
    else if (currentAlgorithm.value === 'selection') sortGenerator.value = selectionSortGen();
    else if (currentAlgorithm.value === 'insertion') sortGenerator.value = insertionSortGen();
  }
  isPaused.value = true;
  sortGenerator.value?.next();
};

const stopSorting = () => {
  isPaused.value = true;
};

const resetSorting = () => {
  isSorting.value = false;
  isPaused.value = false;
  currentPseudoLine.value = -1;
  generateRandomSortItems();
};

// Helper to trigger highlight
const triggerHighlight = (id: string) => {
  highlightedId.value = id;
  setTimeout(() => {
    if (highlightedId.value === id) {
      highlightedId.value = null;
    }
  }, 500);
};

// Handle Stack Operations
const push = () => {
  if (inputValue.value.trim() && items.value.length < MAX_SIZE) {
    const newItemValue = inputValue.value.trim();
    const id = `item-${Date.now()}`;
    items.value.push({ id, value: newItemValue });
    inputValue.value = "";
    lastAction.value = `已将 "${newItemValue}" PUSH 入栈。`;
    triggerHighlight(id);
    nextTick(() => inputRef.value?.focus());
  }
};

const pop = () => {
  if (items.value.length > 0) {
    const removed = items.value.pop();
    lastAction.value = `正在 POP 出栈 "${removed?.value}"...`;
  }
};

// Handle Queue Operations
const enqueue = () => {
  if (inputValue.value.trim() && items.value.length < MAX_SIZE) {
    const newItemValue = inputValue.value.trim();
    const id = `item-${Date.now()}`;
    items.value.push({ id, value: newItemValue });
    inputValue.value = "";
    lastAction.value = `已将 "${newItemValue}" ENQUEUE 入队。`;
    triggerHighlight(id);
    nextTick(() => inputRef.value?.focus());
  }
};

const dequeue = () => {
  if (items.value.length > 0) {
    const removed = items.value.shift();
    lastAction.value = `正在 DEQUEUE 出队 "${removed?.value}"...`;
  }
};

const clear = () => {
  items.value = [];
  inputValue.value = "";
  lastAction.value = "已清空所有元素。";
};

const handleKeyPress = (e: KeyboardEvent) => {
  if (e.key === "Enter") {
    if (mode.value === "stack") push();
    else enqueue();
  }
};

const setMode = (newMode: Mode) => {
  mode.value = newMode;
  items.value = [];
  lastAction.value = null;
  if (newMode === 'sorting') {
    generateRandomSortItems();
  }
};

// Custom SVG component equivalent
const ArrowLeftIcon = {
  template: `
    <svg 
      xmlns="http://www.w3.org/2000/svg" 
      width="24" 
      height="24" 
      viewBox="0 0 24 24" 
      fill="none" 
      stroke="currentColor" 
      stroke-width="2" 
      stroke-linecap="round" 
      stroke-linejoin="round"
    >
      <path d="m12 19-7-7 7-7"/>
      <path d="M19 12H5"/>
    </svg>
  `
};
</script>

<template>
  <div class="min-h-screen bg-stone-50 text-stone-900 font-sans selection:bg-emerald-100 p-4 md:p-8">
    <div class="max-w-4xl mx-auto">
      <!-- Header -->
      <header class="mb-12 flex flex-col md:flex-row md:items-end justify-between gap-4">
        <div>
          <h1 class="text-4xl font-medium tracking-tight mb-2">数据结构交互式学习工具</h1>
          <p class="text-stone-500 max-w-md">
            探索 <span class="text-emerald-600 font-medium">栈</span>、<span class="text-emerald-600 font-medium">队列</span> 和 <span class="text-emerald-600 font-medium">排序</span> 在内存中是如何管理数据的。
          </p>
        </div>
        
        <div class="flex bg-stone-200 p-1 rounded-xl w-fit">
          <button 
            @click="setMode('stack')"
            :class="[
              'px-4 py-2 rounded-lg text-sm font-medium transition-all',
              mode === 'stack' ? 'bg-white shadow-sm text-emerald-600' : 'text-stone-600 hover:text-stone-900'
            ]"
          >
            <Layers class="inline-block w-4 h-4 mr-2" />
            栈 (Stack)
          </button>
          <button 
            @click="setMode('queue')"
            :class="[
              'px-4 py-2 rounded-lg text-sm font-medium transition-all',
              mode === 'queue' ? 'bg-white shadow-sm text-emerald-600' : 'text-stone-600 hover:text-stone-900'
            ]"
          >
            <ListOrdered class="inline-block w-4 h-4 mr-2" />
            队列 (Queue)
          </button>
          <button 
            @click="setMode('sorting')"
            :class="[
              'px-4 py-2 rounded-lg text-sm font-medium transition-all',
              mode === 'sorting' ? 'bg-white shadow-sm text-emerald-600' : 'text-stone-600 hover:text-stone-900'
            ]"
          >
            <BarChart2 class="inline-block w-4 h-4 mr-2" />
            排序 (Sorting)
          </button>
        </div>
      </header>

      <main class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch min-h-[600px]">
        <!-- Left Sidebar: Control Area -->
        <section class="lg:col-span-4 flex flex-col gap-6">
          <div class="bg-white p-6 rounded-2xl shadow-sm border border-stone-200 flex-1">
            <div class="flex items-center gap-2 mb-6">
              <div class="w-8 h-8 rounded-lg bg-emerald-100 flex items-center justify-center text-emerald-600">
                <component :is="mode === 'stack' ? Layers : mode === 'queue' ? ListOrdered : BarChart2" class="w-4 h-4" />
              </div>
              <h2 class="text-sm font-bold uppercase tracking-wider text-stone-800">控制面板</h2>
            </div>
            
            <div class="space-y-6">
              <!-- Stack/Queue Controls -->
              <template v-if="mode !== 'sorting'">
                <div>
                  <label class="block text-[10px] font-bold text-stone-400 mb-2 uppercase tracking-widest">输入值</label>
                  <div class="relative">
                    <input 
                      ref="inputRef"
                      type="text" 
                      v-model="inputValue"
                      @keypress="handleKeyPress"
                      placeholder="输入内容..."
                      maxLength="10"
                      :disabled="items.length >= MAX_SIZE"
                      class="w-full pl-4 pr-12 py-4 rounded-xl border border-stone-200 focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500 transition-all disabled:bg-stone-50 disabled:cursor-not-allowed font-medium"
                    />
                    <div class="absolute right-4 top-1/2 -translate-y-1/2 text-stone-300">
                      <ArrowRight :class="['w-5 h-5 transition-transform', inputValue ? 'translate-x-1 text-emerald-400' : '']" />
                    </div>
                  </div>
                  <div class="mt-3 flex justify-between items-center">
                    <span class="text-[10px] font-bold text-stone-400 uppercase">容量</span>
                    <div class="flex gap-1">
                      <div 
                        v-for="i in MAX_SIZE" 
                        :key="i" 
                        :class="['w-2 h-2 rounded-full transition-colors', (i-1) < items.length ? 'bg-emerald-500' : 'bg-stone-200']" 
                      />
                    </div>
                  </div>
                </div>

                <div class="space-y-3">
                  <template v-if="mode === 'stack'">
                    <button 
                      @click="push"
                      :disabled="!inputValue.trim() || items.length >= MAX_SIZE"
                      class="w-full flex items-center justify-between bg-emerald-600 text-white px-6 py-4 rounded-xl font-bold hover:bg-emerald-700 disabled:opacity-50 disabled:cursor-not-allowed transition-all shadow-lg shadow-emerald-200 group"
                    >
                      <span>PUSH 入栈</span>
                      <Plus class="w-5 h-5 group-hover:rotate-90 transition-transform" />
                    </button>
                    <button 
                      @click="pop"
                      :disabled="items.length === 0"
                      class="w-full flex items-center justify-between bg-white text-stone-700 border-2 border-stone-100 px-6 py-4 rounded-xl font-bold hover:border-emerald-200 hover:text-emerald-600 disabled:opacity-50 disabled:cursor-not-allowed transition-all"
                    >
                      <span>POP 出栈</span>
                      <Minus class="w-5 h-5" />
                    </button>
                  </template>
                  <template v-else>
                    <button 
                      @click="enqueue"
                      :disabled="!inputValue.trim() || items.length >= MAX_SIZE"
                      class="w-full flex items-center justify-between bg-emerald-600 text-white px-6 py-4 rounded-xl font-bold hover:bg-emerald-700 disabled:opacity-50 disabled:cursor-not-allowed transition-all shadow-lg shadow-emerald-200 group"
                    >
                      <span>ENQUEUE 入队</span>
                      <Plus class="w-5 h-5 group-hover:rotate-90 transition-transform" />
                    </button>
                    <button 
                      @click="dequeue"
                      :disabled="items.length === 0"
                      class="w-full flex items-center justify-between bg-white text-stone-700 border-2 border-stone-100 px-6 py-4 rounded-xl font-bold hover:border-emerald-200 hover:text-emerald-600 disabled:opacity-50 disabled:cursor-not-allowed transition-all"
                    >
                      <span>DEQUEUE 出队</span>
                      <Minus class="w-5 h-5" />
                    </button>
                  </template>
                </div>

                <div class="pt-4 border-t border-stone-100">
                  <button 
                    @click="clear"
                    :disabled="items.length === 0"
                    class="w-full flex items-center justify-center gap-2 text-stone-400 hover:text-red-500 text-[10px] font-black uppercase tracking-widest py-2 transition-colors disabled:opacity-0"
                  >
                    <Trash2 class="w-3 h-3" /> 清空所有元素
                  </button>
                </div>
              </template>

              <!-- Sorting Controls -->
              <template v-else>
                <div class="space-y-4">
                  <div>
                    <label class="block text-[10px] font-bold text-stone-400 mb-2 uppercase tracking-widest">选择算法</label>
                    <select 
                      v-model="currentAlgorithm" 
                      :disabled="isSorting"
                      class="w-full bg-white border border-stone-200 rounded-xl px-4 py-3 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-emerald-500/20 focus:border-emerald-500 appearance-none cursor-pointer"
                    >
                      <option v-for="(algo, key) in algorithms" :key="key" :value="key">
                        {{ algo.name }}
                      </option>
                    </select>
                  </div>

                  <div>
                    <div class="flex justify-between items-center mb-2">
                      <label class="block text-[10px] font-bold text-stone-400 uppercase tracking-widest">演示速度</label>
                      <span class="text-[10px] font-bold text-emerald-600">{{ sortSpeed }}ms</span>
                    </div>
                    <input 
                      type="range" 
                      v-model.number="sortSpeed" 
                      min="50" 
                      max="1000" 
                      step="50"
                      class="w-full h-1.5 bg-stone-200 rounded-lg appearance-none cursor-pointer accent-emerald-600"
                    />
                  </div>

                  <button 
                    @click="resetSorting"
                    class="w-full flex items-center justify-between bg-white text-stone-700 border-2 border-stone-100 px-6 py-4 rounded-xl font-bold hover:border-emerald-200 hover:text-emerald-600 transition-all"
                  >
                    <span>重置数列</span>
                    <RefreshCw class="w-5 h-5" />
                  </button>

                  <div class="grid grid-cols-2 gap-3">
                    <button 
                      v-if="!isSorting || isPaused"
                      @click="startSorting"
                      class="flex items-center justify-center gap-2 bg-emerald-600 text-white px-4 py-4 rounded-xl font-bold hover:bg-emerald-700 transition-all shadow-lg shadow-emerald-200 group"
                    >
                      <Play class="w-4 h-4" />
                      <span>{{ isPaused ? '继续' : '开始' }}</span>
                    </button>
                    <button 
                      v-else
                      @click="stopSorting"
                      class="flex items-center justify-center gap-2 bg-amber-500 text-white px-4 py-4 rounded-xl font-bold hover:bg-amber-600 transition-all shadow-lg shadow-amber-200"
                    >
                      <Square class="w-4 h-4" />
                      <span>暂停</span>
                    </button>

                    <button 
                      @click="nextStep"
                      class="flex items-center justify-center gap-2 bg-white text-stone-700 border-2 border-stone-100 px-4 py-4 rounded-xl font-bold hover:border-emerald-200 hover:text-emerald-600 transition-all"
                    >
                      <ArrowRight class="w-4 h-4" />
                      <span>单步</span>
                    </button>
                  </div>
                </div>

                <div class="pt-6 border-t border-stone-100">
                  <h4 class="text-[10px] font-black uppercase tracking-widest text-stone-400 mb-2">算法说明</h4>
                  <p class="text-[11px] text-stone-500 leading-relaxed mb-4">
                    {{ algorithms[currentAlgorithm].description }}
                  </p>
                  
                  <div class="bg-stone-50 rounded-xl p-4 font-mono text-[10px] leading-relaxed border border-stone-100">
                    <div 
                      v-for="(line, idx) in algorithms[currentAlgorithm].code" 
                      :key="idx"
                      :class="[
                        'transition-colors duration-200 px-2 py-0.5 rounded',
                        currentPseudoLine === idx ? 'bg-emerald-100 text-emerald-700 font-bold' : 'text-stone-400'
                      ]"
                    >
                      {{ line }}
                    </div>
                  </div>
                </div>
              </template>
            </div>
          </div>

          <div class="bg-stone-900 p-6 rounded-2xl text-white">
            <div class="flex items-center gap-2 text-emerald-400 mb-3">
              <Info class="w-4 h-4" />
              <h3 class="text-[10px] font-black uppercase tracking-widest">状态日志</h3>
            </div>
            <div class="h-12 flex items-center">
              <transition name="fade-slide" mode="out-in">
                <p v-if="lastAction" :key="lastAction" class="text-xs text-stone-400 leading-relaxed font-mono">
                  {{ ">" }} {{ lastAction }}
                </p>
                <p v-else class="text-xs text-stone-600 font-mono italic">等待操作...</p>
              </transition>
            </div>
          </div>
        </section>

        <!-- Right Canvas: Visualization Area -->
        <section class="lg:col-span-8 bg-white rounded-3xl shadow-sm border border-stone-200 relative overflow-hidden flex flex-col">
          <div class="p-6 border-b border-stone-50 flex justify-between items-center bg-stone-50/50">
            <div class="flex items-center gap-3">
              <div class="flex gap-1">
                <div class="w-2 h-2 rounded-full bg-red-400/20" />
                <div class="w-2 h-2 rounded-full bg-amber-400/20" />
                <div class="w-2 h-2 rounded-full bg-emerald-400/20" />
              </div>
              <span class="text-[10px] font-black uppercase tracking-[0.3em] text-stone-400">内存画布</span>
            </div>
            <div class="text-[10px] font-bold text-emerald-600 bg-emerald-50 px-3 py-1 rounded-full uppercase tracking-wider">
              {{ mode === "stack" ? "栈" : mode === "queue" ? "队列" : algorithms[currentAlgorithm].name }} 模式激活
            </div>
          </div>

          <div class="flex-1 flex items-center justify-center p-8 md:p-12 relative overflow-hidden">
            <!-- Stack Visualization -->
            <div v-if="mode === 'stack'" class="flex flex-col-reverse items-center justify-end w-full max-w-[240px] border-x-4 border-b-4 border-stone-100 rounded-b-3xl pt-32 pb-6 min-h-[400px] relative bg-stone-50/30">
              <TransitionGroup name="stack-item" tag="div" class="w-full px-4 flex flex-col-reverse">
                <div
                  v-for="(item, idx) in items"
                  :key="item.id"
                  :class="[
                    'w-full h-14 flex items-center justify-center mb-3 rounded-2xl text-xl font-black shadow-md border-2 transition-all duration-500 relative',
                    idx === items.length - 1 ? 'bg-emerald-600 border-emerald-400 text-white z-10' : 'bg-white border-stone-100 text-stone-700',
                    highlightedId === item.id ? 'ring-4 ring-emerald-400 ring-offset-2 scale-105' : ''
                  ]"
                >
                  {{ item.value }}
                  
                  <!-- Top Label -->
                  <div 
                    v-if="idx === items.length - 1"
                    class="absolute -right-24 flex items-center gap-2 text-emerald-500 whitespace-nowrap"
                  >
                    <ArrowLeftIcon class="w-5 h-5" />
                    <span class="text-[10px] font-black uppercase tracking-widest">栈顶 (Top)</span>
                  </div>
                </div>
              </TransitionGroup>
              
              <div v-if="items.length === 0" class="absolute inset-0 flex flex-col items-center justify-center text-stone-200 gap-4">
                <Layers class="w-12 h-12 opacity-20" />
                <span class="text-xs font-bold uppercase tracking-widest opacity-40">栈为空</span>
              </div>
            </div>

            <!-- Queue Visualization -->
            <div v-else-if="mode === 'queue'" class="w-full flex items-center justify-start min-h-[200px] bg-stone-50/30 rounded-3xl border-2 border-dashed border-stone-100 relative px-8">
              <TransitionGroup name="queue-item" tag="div" class="flex items-center gap-4 w-full h-full">
                <div
                  v-for="(item, idx) in items"
                  :key="item.id"
                  :class="[
                    'min-w-[100px] h-24 flex flex-col items-center justify-center rounded-2xl text-2xl font-black shadow-md border-2 relative transition-all duration-500',
                    idx === 0 ? 'bg-emerald-600 border-emerald-400 text-white z-10' : 'bg-white border-stone-100 text-stone-700',
                    highlightedId === item.id ? 'ring-4 ring-emerald-400 ring-offset-2 scale-105' : ''
                  ]"
                >
                  {{ item.value }}
                  
                  <!-- Labels -->
                  <div v-if="idx === 0" class="absolute -top-12 flex flex-col items-center gap-1 text-emerald-500 whitespace-nowrap">
                    <span class="text-[10px] font-black uppercase tracking-widest">队首 (Front)</span>
                    <ArrowDown class="w-4 h-4" />
                  </div>
                  <div v-if="idx === items.length - 1 && items.length > 1" class="absolute -bottom-12 flex flex-col items-center gap-1 text-stone-400 whitespace-nowrap">
                    <ArrowUp class="w-4 h-4" />
                    <span class="text-[10px] font-black uppercase tracking-widest">队尾 (Rear)</span>
                  </div>
                </div>
              </TransitionGroup>

              <div v-if="items.length === 0" class="w-full flex flex-col items-center justify-center text-stone-200 gap-4">
                <ListOrdered class="w-12 h-12 opacity-20" />
                <span class="text-xs font-bold uppercase tracking-widest opacity-40">队列为空</span>
              </div>
            </div>

            <!-- Sorting Visualization -->
            <div v-else class="w-full h-full flex items-end justify-center gap-2 px-4 pb-12">
              <TransitionGroup name="sort-item" tag="div" class="flex items-end justify-center gap-2 w-full h-full">
                <div
                  v-for="item in sortItems"
                  :key="item.id"
                  :style="{ height: `${item.value}%` }"
                  :class="[
                    'flex-1 min-w-[30px] max-w-[60px] rounded-t-xl flex items-end justify-center pb-4 text-xs font-bold transition-all duration-500',
                    item.status === 'default' ? 'bg-stone-100 text-stone-400' :
                    item.status === 'comparing' ? 'bg-amber-400 text-white scale-105 z-10 shadow-lg' :
                    item.status === 'swapping' ? 'bg-red-400 text-white scale-110 z-20 shadow-xl' :
                    'bg-emerald-500 text-white'
                  ]"
                >
                  <span class="rotate-[-90deg] md:rotate-0">{{ item.value }}</span>
                </div>
              </TransitionGroup>
            </div>
          </div>
        </section>
      </main>

      <!-- Footer Info -->
      <footer class="mt-16 pt-8 border-t border-stone-200 text-center">
        <p class="text-xs text-stone-400 flex items-center justify-center gap-4">
          <span>专为交互式学习打造</span>
          <span class="w-1 h-1 rounded-full bg-stone-200" />
          <span>现代数据结构</span>
        </p>
      </footer>
    </div>
  </div>
</template>

<style scoped>
/* Fade Slide for Log */
.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: all 0.3s ease;
}
.fade-slide-enter-from {
  opacity: 0;
  transform: translateX(-10px);
}
.fade-slide-leave-to {
  opacity: 0;
  transform: translateX(10px);
}

/* Stack Animations: Slide from top, Pop to top */
.stack-item-enter-active,
.stack-item-leave-active {
  transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.stack-item-enter-from {
  opacity: 0;
  transform: translateY(-100px) scale(0.5);
}
.stack-item-leave-to {
  opacity: 0;
  transform: translateY(-100px) scale(0.5);
}

/* Queue Animations: Enqueue from right, Dequeue to left */
.queue-item-enter-active,
.queue-item-leave-active {
  transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.queue-item-enter-from {
  opacity: 0;
  transform: translateX(100px) scale(0.5);
}
.queue-item-leave-to {
  opacity: 0;
  transform: translateX(-100px) scale(0.5);
}

/* Smooth movement for remaining items */
.stack-item-move,
.queue-item-move,
.sort-item-move {
  transition: transform 0.5s ease;
}

.sort-item-enter-active,
.sort-item-leave-active {
  transition: all 0.5s ease;
}
.sort-item-enter-from,
.sort-item-leave-to {
  opacity: 0;
  transform: scaleY(0);
}
</style>
