[Uploading index.html…]()
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>올인원 플래너 · DayFlow</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Pretendard Font for clean Korean typography -->
    <link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable.min.css" />
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Google Identity Services (OAuth 2.0) -->
    <script src="https://accounts.google.com/gsi/client" async defer></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Pretendard Variable"', 'Pretendard', '-apple-system', 'BlinkMacSystemFont', 'system-ui', 'Roboto', 'sans-serif'],
                    },
                    colors: {
                        canvas: '#F8F9FA',
                        surface: '#FFFFFF',
                        subtle: '#F1F3F5',
                        borderline: '#E9ECEF',
                        ink: '#212529',
                        muted: '#868E96',
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #F6F7F9;
            color: #1F2937;
            -webkit-font-smoothing: antialiased;
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: #D1D5DB;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #9CA3AF;
        }
        .calendar-cell {
            min-height: 92px;
            transition: all 0.15s ease;
        }
        @media (max-width: 768px) {
            .calendar-cell {
                min-height: 68px;
            }
        }
        .tab-active {
            background-color: #111827;
            color: #FFFFFF;
            box-shadow: 0 2px 6px rgba(17, 24, 39, 0.15);
        }
        .fade-in {
            animation: fadeIn 0.2s ease-out;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(4px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- Top Navigation Bar -->
    <header class="bg-white/90 backdrop-blur-md border-b border-gray-200/80 sticky top-0 z-30">
        <div class="max-w-[1440px] mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
            <!-- Brand -->
            <div class="flex items-center gap-2.5">
                <div class="w-9 h-9 rounded-xl bg-gray-900 text-white flex items-center justify-center shadow-sm">
                    <i data-lucide="calendar-check-2" class="w-5 h-5"></i>
                </div>
                <div>
                    <h1 class="text-base sm:text-lg font-bold tracking-tight text-gray-900 leading-none">DayFlow</h1>
                    <p class="text-[11px] text-gray-400 font-medium mt-0.5 hidden sm:block">올인원 라이프 플래너</p>
                </div>
            </div>

            <!-- Monthly Summary Quick Pill (Desktop) -->
            <div class="hidden lg:flex items-center gap-4 bg-gray-50 border border-gray-200/70 rounded-full px-4 py-1.5 text-xs">
                <span class="text-gray-500 font-medium" id="headerMonthLabel">2026년 12월 요약</span>
                <span class="w-px h-3.5 bg-gray-200"></span>
                <span class="flex items-center gap-1.5 text-emerald-600 font-semibold">
                    <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
                    수입 <span id="headerIncome">0원</span>
                </span>
                <span class="flex items-center gap-1.5 text-rose-500 font-semibold">
                    <span class="w-1.5 h-1.5 rounded-full bg-rose-500"></span>
                    지출 <span id="headerExpense">0원</span>
                </span>
                <span class="w-px h-3.5 bg-gray-200"></span>
                <span class="text-gray-700 font-bold">
                    잔액 <span id="headerBalance">0원</span>
                </span>
            </div>

            <!-- Action Buttons -->
            <div class="flex items-center gap-2">
                <button onclick="openGoogleModal()" class="inline-flex items-center gap-1.5 px-3 py-2 text-xs sm:text-sm font-medium text-gray-700 bg-white border border-gray-200 rounded-xl hover:bg-gray-50 transition">
                    <i data-lucide="calendar-sync" class="w-4 h-4 text-gray-500"></i>
                    <span class="hidden sm:inline">구글 캘린더 연동</span>
                    <span id="gcalHeaderBadge" class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded-full text-[10px] font-bold bg-gray-100 text-gray-500">
                        <span class="w-1.5 h-1.5 rounded-full bg-gray-400"></span>미연결
                    </span>
                </button>
                <button onclick="openCategoryModal()" class="inline-flex items-center gap-1.5 px-3 py-2 text-xs sm:text-sm font-medium text-gray-700 bg-white border border-gray-200 rounded-xl hover:bg-gray-50 transition">
                    <i data-lucide="palette" class="w-4 h-4 text-gray-500"></i>
                    <span class="hidden sm:inline">카테고리 설정</span>
                </button>
                <button onclick="goToToday()" class="inline-flex items-center gap-1.5 px-3 py-2 text-xs sm:text-sm font-medium text-gray-700 bg-gray-100 rounded-xl hover:bg-gray-200/80 transition">
                    오늘
                </button>
            </div>
        </div>
    </header>

    <!-- Main Workspace -->
    <main class="flex-1 max-w-[1440px] w-full mx-auto px-3 sm:px-6 py-4 sm:py-6">
        <div class="grid grid-cols-1 xl:grid-cols-12 gap-5 items-start">

            <!-- LEFT: Monthly Calendar (7 cols on XL) -->
            <section class="xl:col-span-7 bg-white rounded-3xl border border-gray-200/80 shadow-sm overflow-hidden">
                <!-- Calendar Header -->
                <div class="px-5 py-4 flex items-center justify-between border-b border-gray-100">
                    <div class="flex items-center gap-2 sm:gap-3">
                        <h2 id="calendarTitle" class="text-lg sm:text-xl font-bold text-gray-900 tracking-tight">2026년 12월</h2>
                        <div class="flex items-center gap-1">
                            <button onclick="changeMonth(-1)" class="p-1.5 rounded-lg hover:bg-gray-100 text-gray-600 transition" title="이전 달">
                                <i data-lucide="chevron-left" class="w-5 h-5"></i>
                            </button>
                            <button onclick="changeMonth(1)" class="p-1.5 rounded-lg hover:bg-gray-100 text-gray-600 transition" title="다음 달">
                                <i data-lucide="chevron-right" class="w-5 h-5"></i>
                            </button>
                        </div>
                    </div>
                    <div class="flex items-center gap-3 text-[11px] sm:text-xs text-gray-500">
                        <span class="flex items-center gap-1"><i data-lucide="check-square" class="w-3.5 h-3.5 text-gray-400"></i> 할 일</span>
                        <span class="flex items-center gap-1"><i data-lucide="wallet" class="w-3.5 h-3.5 text-rose-400"></i> 지출</span>
                        <span class="flex items-center gap-1"><i data-lucide="image" class="w-3.5 h-3.5 text-indigo-400"></i> 사진</span>
                    </div>
                </div>

                <!-- Day of Week Header -->
                <div class="grid grid-cols-7 border-b border-gray-100 bg-gray-50/60">
                    <div class="py-2.5 text-center text-xs font-semibold text-rose-500">일</div>
                    <div class="py-2.5 text-center text-xs font-semibold text-gray-500">월</div>
                    <div class="py-2.5 text-center text-xs font-semibold text-gray-500">화</div>
                    <div class="py-2.5 text-center text-xs font-semibold text-gray-500">수</div>
                    <div class="py-2.5 text-center text-xs font-semibold text-gray-500">목</div>
                    <div class="py-2.5 text-center text-xs font-semibold text-gray-500">금</div>
                    <div class="py-2.5 text-center text-xs font-semibold text-blue-500">토</div>
                </div>

                <!-- Calendar Grid -->
                <div id="calendarGrid" class="grid grid-cols-7 divide-x divide-y divide-gray-100">
                    <!-- Rendered by JS -->
                </div>

                <!-- Monthly Account Summary Bar (Mobile/Compact visible inside calendar card) -->
                <div class="lg:hidden grid grid-cols-3 divide-x divide-gray-100 border-t border-gray-100 bg-gray-50/50 text-center py-3">
                    <div>
                        <p class="text-[11px] text-gray-400 font-medium">월 수입</p>
                        <p id="mobileIncome" class="text-xs sm:text-sm font-bold text-emerald-600 mt-0.5">0원</p>
                    </div>
                    <div>
                        <p class="text-[11px] text-gray-400 font-medium">월 지출</p>
                        <p id="mobileExpense" class="text-xs sm:text-sm font-bold text-rose-500 mt-0.5">0원</p>
                    </div>
                    <div>
                        <p class="text-[11px] text-gray-400 font-medium">잔액</p>
                        <p id="mobileBalance" class="text-xs sm:text-sm font-bold text-gray-900 mt-0.5">0원</p>
                    </div>
                </div>
            </section>

            <!-- RIGHT: Daily Workspace (5 cols on XL) -->
            <section class="xl:col-span-5 bg-white rounded-3xl border border-gray-200/80 shadow-sm flex flex-col overflow-hidden xl:sticky xl:top-20 xl:max-h-[calc(100vh-6.5rem)]">
                <!-- Selected Date Header -->
                <div class="px-5 pt-5 pb-3 border-b border-gray-100 bg-white">
                    <div class="flex items-start justify-between gap-2">
                        <div>
                            <div class="flex items-center gap-2">
                                <h3 id="selectedDateTitle" class="text-lg font-bold text-gray-900">12월 23일 (수)</h3>
                                <span id="selectedDateBadge" class="hidden text-[10px] font-semibold px-2 py-0.5 rounded-full bg-indigo-50 text-indigo-600">오늘</span>
                            </div>
                            <p id="selectedDateSummary" class="text-xs text-gray-500 mt-1">남은 할 일 0개 · 일정 0개</p>
                        </div>
                    </div>

                    <!-- Navigation Tabs -->
                    <div class="grid grid-cols-4 gap-1.5 mt-4 p-1 bg-gray-100/90 rounded-2xl">
                        <button onclick="switchTab('todo')" id="tab-todo" class="tab-btn tab-active flex items-center justify-center gap-1.5 py-2 rounded-xl text-xs font-semibold transition">
                            <i data-lucide="check-square" class="w-3.5 h-3.5"></i>
                            <span>투두</span>
                        </button>
                        <button onclick="switchTab('schedule')" id="tab-schedule" class="tab-btn text-gray-600 hover:text-gray-900 flex items-center justify-center gap-1.5 py-2 rounded-xl text-xs font-semibold transition">
                            <i data-lucide="clock" class="w-3.5 h-3.5"></i>
                            <span>타임테이블</span>
                        </button>
                        <button onclick="switchTab('account')" id="tab-account" class="tab-btn text-gray-600 hover:text-gray-900 flex items-center justify-center gap-1.5 py-2 rounded-xl text-xs font-semibold transition">
                            <i data-lucide="wallet" class="w-3.5 h-3.5"></i>
                            <span>가계부</span>
                        </button>
                        <button onclick="switchTab('photo')" id="tab-photo" class="tab-btn text-gray-600 hover:text-gray-900 flex items-center justify-center gap-1.5 py-2 rounded-xl text-xs font-semibold transition">
                            <i data-lucide="image" class="w-3.5 h-3.5"></i>
                            <span>사진</span>
                        </button>
                    </div>
                </div>

                <!-- Scrollable Tab Content Area -->
                <div class="flex-1 overflow-y-auto p-5 space-y-5">

                    <!-- ==================== TAB 1: TODO LIST ==================== -->
                    <div id="panel-todo" class="tab-panel space-y-4 fade-in">
                        <!-- Add Main Todo Form -->
                        <form onsubmit="addTodo(event)" class="bg-gray-50/80 border border-gray-200/70 rounded-2xl p-3 space-y-2.5">
                            <div class="flex items-center gap-2">
                                <input type="text" id="todoInput" required placeholder="새로운 할 일을 입력하세요..."
                                    class="flex-1 bg-white border border-gray-200 rounded-xl px-3.5 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-gray-900/10 focus:border-gray-400">
                                <button type="submit" class="px-4 py-2 bg-gray-900 text-white text-sm font-semibold rounded-xl hover:bg-gray-800 transition shrink-0">
                                    추가
                                </button>
                            </div>
                            <div class="flex items-center gap-2 overflow-x-auto pb-0.5" id="todoCategorySelector">
                                <!-- Category pills rendered by JS -->
                            </div>
                        </form>

                        <!-- Category Filter Bar -->
                        <div class="space-y-2">
                            <div id="todoFilterBar" class="flex items-center gap-1.5 overflow-x-auto pb-1">
                                <!-- Filter chips rendered by JS -->
                            </div>
                            <div id="todoFilterNotice" class="hidden items-center justify-between px-3 py-1.5 rounded-xl bg-gray-50 border border-gray-200/70 text-[11px] text-gray-600">
                                <span id="todoFilterNoticeText" class="font-medium"></span>
                                <button type="button" onclick="setTodoFilter('all')" class="text-gray-900 font-semibold hover:underline">전체 보기</button>
                            </div>
                        </div>

                        <!-- Active Todos -->
                        <div id="activeTodoList" class="space-y-2.5">
                            <!-- Rendered by JS -->
                        </div>

                        <!-- Completed Todos Accordion -->
                        <div id="completedTodoSection" class="hidden pt-2 border-t border-gray-100">
                            <button onclick="toggleCompletedAccordion()" class="w-full flex items-center justify-between px-3 py-2 rounded-xl bg-gray-50 hover:bg-gray-100 transition text-xs font-semibold text-gray-500">
                                <span class="flex items-center gap-2">
                                    <i data-lucide="check-circle-2" class="w-4 h-4 text-emerald-500"></i>
                                    완료된 항목 보기 (<span id="completedCount">0</span>)
                                </span>
                                <i id="completedChevron" data-lucide="chevron-down" class="w-4 h-4 transition-transform"></i>
                            </button>
                            <div id="completedTodoList" class="hidden space-y-2 mt-2.5">
                                <!-- Rendered by JS -->
                            </div>
                        </div>
                    </div>

                    <!-- ==================== TAB 2: TIMETABLE ==================== -->
                    <div id="panel-schedule" class="tab-panel hidden space-y-4 fade-in">
                        <!-- Add Schedule Form -->
                        <form onsubmit="addSchedule(event)" class="bg-gray-50/80 border border-gray-200/70 rounded-2xl p-3.5 space-y-2.5">
                            <div class="grid grid-cols-2 gap-2">
                                <div>
                                    <label class="block text-[11px] font-medium text-gray-500 mb-1">시작 시간</label>
                                    <input type="time" id="schedStart" value="09:00" required class="w-full bg-white border border-gray-200 rounded-xl px-3 py-1.5 text-sm focus:outline-none focus:border-gray-400">
                                </div>
                                <div>
                                    <label class="block text-[11px] font-medium text-gray-500 mb-1">종료 시간</label>
                                    <input type="time" id="schedEnd" value="10:00" required class="w-full bg-white border border-gray-200 rounded-xl px-3 py-1.5 text-sm focus:outline-none focus:border-gray-400">
                                </div>
                            </div>
                            <input type="text" id="schedTitle" required placeholder="일정 제목 (예: 팀 주간 회의)" class="w-full bg-white border border-gray-200 rounded-xl px-3.5 py-2 text-sm focus:outline-none focus:border-gray-400">
                            <input type="text" id="schedMemo" placeholder="간단한 메모 (선택)" class="w-full bg-white border border-gray-200 rounded-xl px-3.5 py-1.5 text-xs focus:outline-none focus:border-gray-400">
                            <div class="flex items-center justify-between gap-2 pt-1">
                                <div class="flex items-center gap-1.5 overflow-x-auto" id="schedCategorySelector">
                                    <!-- Category pills rendered by JS -->
                                </div>
                                <button type="submit" class="px-4 py-1.5 bg-gray-900 text-white text-xs font-semibold rounded-xl hover:bg-gray-800 transition shrink-0">
                                    일정 등록
                                </button>
                            </div>
                        </form>

                        <!-- Timeline List -->
                        <div id="scheduleTimeline" class="space-y-2.5">
                            <!-- Rendered by JS -->
                        </div>
                    </div>

                    <!-- ==================== TAB 3: ACCOUNT BOOK ==================== -->
                    <div id="panel-account" class="tab-panel hidden space-y-4 fade-in">
                        <!-- Daily & Monthly Mini Summary -->
                        <div class="grid grid-cols-3 gap-2">
                            <div class="bg-emerald-50/70 border border-emerald-100 rounded-2xl p-3">
                                <p class="text-[11px] text-emerald-700 font-medium">오늘 수입</p>
                                <p id="dailyIncome" class="text-sm font-bold text-emerald-700 mt-0.5">0원</p>
                            </div>
                            <div class="bg-rose-50/70 border border-rose-100 rounded-2xl p-3">
                                <p class="text-[11px] text-rose-600 font-medium">오늘 지출</p>
                                <p id="dailyExpense" class="text-sm font-bold text-rose-600 mt-0.5">0원</p>
                            </div>
                            <div class="bg-gray-50 border border-gray-200/70 rounded-2xl p-3">
                                <p class="text-[11px] text-gray-500 font-medium">월 잔액</p>
                                <p id="accountMonthBalance" class="text-sm font-bold text-gray-900 mt-0.5">0원</p>
                            </div>
                        </div>

                        <!-- Add Account Entry Form -->
                        <form onsubmit="addAccountEntry(event)" class="bg-gray-50/80 border border-gray-200/70 rounded-2xl p-3.5 space-y-2.5">
                            <div class="grid grid-cols-2 gap-1.5 bg-white p-1 rounded-xl border border-gray-200/80">
                                <button type="button" id="type-expense" onclick="setAccountType('expense')" class="py-1.5 rounded-lg text-xs font-bold bg-rose-500 text-white transition">지출</button>
                                <button type="button" id="type-income" onclick="setAccountType('income')" class="py-1.5 rounded-lg text-xs font-bold text-gray-500 hover:bg-gray-50 transition">수입</button>
                            </div>
                            <div class="grid grid-cols-2 gap-2">
                                <input type="number" id="accAmount" required min="1" placeholder="금액 (원)" class="bg-white border border-gray-200 rounded-xl px-3 py-2 text-sm focus:outline-none focus:border-gray-400">
                                <select id="accCategory" class="bg-white border border-gray-200 rounded-xl px-3 py-2 text-sm focus:outline-none focus:border-gray-400">
                                    <option value="식비">🍽️ 식비</option>
                                    <option value="카페">☕ 카페/간식</option>
                                    <option value="교통">🚌 교통</option>
                                    <option value="쇼핑">🛍️ 쇼핑</option>
                                    <option value="생활">🏠 생활/공과금</option>
                                    <option value="문화">🎬 문화/취미</option>
                                    <option value="급여">💰 급여</option>
                                    <option value="용돈">🎁 부수입/용돈</option>
                                    <option value="기타">📌 기타</option>
                                </select>
                            </div>
                            <div class="flex items-center gap-2">
                                <input type="text" id="accNote" required placeholder="내역 (예: 점심 식사, 커피)" class="flex-1 bg-white border border-gray-200 rounded-xl px-3.5 py-2 text-sm focus:outline-none focus:border-gray-400">
                                <button type="submit" class="px-4 py-2 bg-gray-900 text-white text-xs font-semibold rounded-xl hover:bg-gray-800 transition shrink-0">
                                    기록
                                </button>
                            </div>
                        </form>

                        <!-- Account Entries for Selected Date -->
                        <div>
                            <h4 class="text-xs font-bold text-gray-500 mb-2">선택한 날짜의 내역</h4>
                            <div id="accountList" class="space-y-2">
                                <!-- Rendered by JS -->
                            </div>
                        </div>
                    </div>

                    <!-- ==================== TAB 4: PHOTO LOG ==================== -->
                    <div id="panel-photo" class="tab-panel hidden space-y-4 fade-in">
                        <!-- Upload Dropzone -->
                        <div id="photoDropzone"
                             ondragover="handleDragOver(event)"
                             ondragleave="handleDragLeave(event)"
                             ondrop="handleDrop(event)"
                             class="border-2 border-dashed border-gray-200 hover:border-gray-400 bg-gray-50/70 rounded-2xl p-5 text-center transition cursor-pointer"
                             onclick="document.getElementById('photoFileInput').click()">
                            <input type="file" id="photoFileInput" accept="image/*" class="hidden" onchange="handlePhotoSelect(event)">
                            <div class="w-10 h-10 mx-auto rounded-full bg-white border border-gray-200 flex items-center justify-center text-gray-500 mb-2">
                                <i data-lucide="camera" class="w-5 h-5"></i>
                            </div>
                            <p class="text-sm font-semibold text-gray-700">사진을 드래그하거나 클릭해서 업로드</p>
                            <p class="text-[11px] text-gray-400 mt-0.5">선택한 날짜의 기록으로 저장됩니다 (JPG, PNG)</p>
                        </div>

                        <!-- Optional Memo Input before/after upload -->
                        <div id="photoPreviewModalArea" class="hidden bg-gray-50 border border-gray-200 rounded-2xl p-3 space-y-2.5">
                            <img id="pendingPhotoImg" src="" alt="미리보기" class="w-full h-44 object-cover rounded-xl">
                            <input type="text" id="photoMemoInput" placeholder="이 사진에 대한 한 줄 메모를 남겨보세요..." class="w-full bg-white border border-gray-200 rounded-xl px-3.5 py-2 text-sm focus:outline-none focus:border-gray-400">
                            <div class="flex justify-end gap-2">
                                <button type="button" onclick="cancelPendingPhoto()" class="px-3 py-1.5 text-xs font-medium text-gray-600 bg-white border border-gray-200 rounded-xl hover:bg-gray-100">취소</button>
                                <button type="button" onclick="savePendingPhoto()" class="px-4 py-1.5 text-xs font-semibold text-white bg-gray-900 rounded-xl hover:bg-gray-800">저장하기</button>
                            </div>
                        </div>

                        <!-- Photo Gallery -->
                        <div id="photoGallery" class="grid grid-cols-2 gap-3">
                            <!-- Rendered by JS -->
                        </div>
                    </div>

                </div>
            </section>
        </div>
    </main>

    <!-- Category Customization Modal -->
    <div id="categoryModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/40 backdrop-blur-sm p-4">
        <div class="bg-white rounded-3xl shadow-xl border border-gray-100 w-full max-w-md overflow-hidden fade-in">
            <div class="px-5 py-4 border-b border-gray-100 flex items-center justify-between">
                <h3 class="text-base font-bold text-gray-900">카테고리 색상 · 아이콘 설정</h3>
                <button onclick="closeCategoryModal()" class="p-1.5 rounded-lg hover:bg-gray-100 text-gray-500">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div id="categoryModalBody" class="p-5 space-y-3 max-h-[60vh] overflow-y-auto">
                <!-- Rendered by JS -->
            </div>
            <div class="px-5 py-3.5 border-t border-gray-100 bg-gray-50 flex justify-end">
                <button onclick="closeCategoryModal()" class="px-5 py-2 bg-gray-900 text-white text-sm font-semibold rounded-xl hover:bg-gray-800 transition">완료</button>
            </div>
        </div>
    </div>

    <!-- Google Calendar OAuth 2.0 Integration Modal -->
    <div id="googleModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/40 backdrop-blur-sm p-4">
        <div class="bg-white rounded-3xl shadow-xl border border-gray-100 w-full max-w-lg overflow-hidden fade-in">
            <div class="px-5 py-4 border-b border-gray-100 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <div class="w-8 h-8 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center">
                        <i data-lucide="calendar-sync" class="w-4 h-4"></i>
                    </div>
                    <div>
                        <h3 class="text-base font-bold text-gray-900 leading-tight">구글 캘린더 연동</h3>
                        <p class="text-[11px] text-gray-400">OAuth 2.0 실시간 양방향 동기화</p>
                    </div>
                </div>
                <button onclick="closeGoogleModal()" class="p-1.5 rounded-lg hover:bg-gray-100 text-gray-500">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div class="p-5 space-y-4 max-h-[70vh] overflow-y-auto">
                <!-- Connection Status Banner -->
                <div id="gcalStatusBox" class="flex items-center justify-between p-3.5 rounded-2xl border border-gray-200 bg-gray-50">
                    <div class="flex items-center gap-2.5">
                        <span id="gcalStatusDot" class="w-2.5 h-2.5 rounded-full bg-gray-400"></span>
                        <div>
                            <p id="gcalStatusText" class="text-xs font-bold text-gray-700">미연결 상태</p>
                            <p id="gcalStatusSub" class="text-[11px] text-gray-400">Client ID를 입력하고 로그인해 주세요.</p>
                        </div>
                    </div>
                    <span id="gcalStatusBadge" class="text-[10px] font-bold px-2.5 py-1 rounded-full bg-gray-200 text-gray-600">미연결</span>
                </div>

                <!-- OAuth 2.0 Client ID Input -->
                <div class="space-y-1.5">
                    <label class="block text-xs font-semibold text-gray-700">Google OAuth 2.0 Client ID</label>
                    <div class="flex items-center gap-2">
                        <input type="text" id="gcalClientIdInput" placeholder="1234567890-xxxx.apps.googleusercontent.com"
                            class="flex-1 bg-white border border-gray-200 rounded-xl px-3 py-2 text-xs font-mono focus:outline-none focus:border-gray-400">
                        <button type="button" onclick="saveGoogleClientId()" class="px-3.5 py-2 bg-gray-900 text-white text-xs font-semibold rounded-xl hover:bg-gray-800 transition shrink-0">
                            저장
                        </button>
                    </div>
                </div>

                <!-- Auth Action Buttons -->
                <div class="grid grid-cols-2 gap-2">
                    <button type="button" id="gcalConnectBtn" onclick="connectGoogleCalendar()" class="flex items-center justify-center gap-1.5 py-2.5 px-4 bg-blue-600 hover:bg-blue-700 text-white text-xs font-semibold rounded-xl transition shadow-sm">
                        <i data-lucide="log-in" class="w-3.5 h-3.5"></i>
                        Google 로그인 / 연결
                    </button>
                    <button type="button" id="gcalDisconnectBtn" onclick="disconnectGoogleCalendar()" class="flex items-center justify-center gap-1.5 py-2.5 px-4 bg-white border border-gray-200 hover:bg-gray-50 text-gray-600 text-xs font-semibold rounded-xl transition">
                        <i data-lucide="log-out" class="w-3.5 h-3.5"></i>
                        연결 해제
                    </button>
                </div>

                <!-- Two-way Sync Buttons -->
                <div class="pt-2 border-t border-gray-100 space-y-2">
                    <p class="text-xs font-semibold text-gray-700">실시간 일정 동기화</p>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                        <button type="button" onclick="importFromGoogleCalendar()" class="flex items-center justify-center gap-1.5 py-2.5 px-3 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 border border-emerald-200 text-xs font-semibold rounded-xl transition">
                            <i data-lucide="download" class="w-3.5 h-3.5"></i>
                            구글 → 플래너 가져오기
                        </button>
                        <button type="button" onclick="exportSelectedDateToGoogle()" class="flex items-center justify-center gap-1.5 py-2.5 px-3 bg-indigo-50 hover:bg-indigo-100 text-indigo-700 border border-indigo-200 text-xs font-semibold rounded-xl transition">
                            <i data-lucide="upload" class="w-3.5 h-3.5"></i>
                            플래너 → 구글 내보내기
                        </button>
                    </div>
                    <p class="text-[11px] text-gray-400">
                        * 가져오기: 현재 보고 있는 월의 <b>선택된 모든 캘린더</b> 일정을 불러옵니다 (종일 일정은 09:00 매핑, 중복 방지).<br>
                        * 내보내기: 선택한 날짜의 타임테이블 일정을 기본 구글 캘린더에 등록합니다.
                    </p>
                </div>

                <!-- Selectable Calendar List (Shown after connecting) -->
                <div id="gcalCalendarListContainer" class="hidden pt-2 border-t border-gray-100 space-y-2">
                    <div class="flex items-center justify-between">
                        <p class="text-xs font-semibold text-gray-700">불러올 캘린더 선택 (<span id="gcalCalendarCount">0</span>)</p>
                        <div class="flex items-center gap-2 text-[11px]">
                            <button type="button" onclick="fetchGoogleCalendarList()" class="text-blue-600 hover:underline font-medium">목록 새로고침</button>
                            <span class="text-gray-300">|</span>
                            <button type="button" onclick="toggleAllGcalCalendars(true)" class="text-gray-600 hover:text-gray-900 font-medium">전체 선택</button>
                        </div>
                    </div>
                    <div id="gcalCalendarList" class="space-y-1.5 max-h-40 overflow-y-auto pr-1">
                        <!-- Populated by JS after OAuth login -->
                    </div>
                </div>

                <!-- Concise Setup Guide -->
                <div class="bg-amber-50/70 border border-amber-200/70 rounded-2xl p-3.5 space-y-1.5 text-[11px] text-amber-900">
                    <p class="font-bold flex items-center gap-1.5">
                        <i data-lucide="info" class="w-3.5 h-3.5"></i>
                        Google Cloud Console 간단 설정 안내
                    </p>
                    <ol class="list-decimal list-inside space-y-1 text-amber-800/90 leading-relaxed">
                        <li>Google Cloud Console에서 프로젝트 생성 후 <b>Google Calendar API</b> 사용 설정</li>
                        <li><b>OAuth 동의 화면</b> 구성 (테스트 사용자에 본인 Gmail 추가)</li>
                        <li><b>사용자 인증 정보 → OAuth 클라이언트 ID (웹 애플리케이션)</b> 생성</li>
                        <li>승인된 JavaScript 원본에 현재 주소 등록: <code id="currentOriginLabel" class="bg-white/80 px-1.5 py-0.5 rounded font-mono text-[10px] border border-amber-200"></code></li>
                    </ol>
                </div>
            </div>

            <div class="px-5 py-3.5 border-t border-gray-100 bg-gray-50 flex justify-end">
                <button onclick="closeGoogleModal()" class="px-5 py-2 bg-gray-900 text-white text-sm font-semibold rounded-xl hover:bg-gray-800 transition">닫기</button>
            </div>
        </div>
    </div>

    <!-- Photo Lightbox Modal -->
    <div id="lightboxModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 backdrop-blur-sm p-4" onclick="closeLightbox()">
        <div class="max-w-2xl w-full bg-white rounded-3xl overflow-hidden shadow-2xl" onclick="event.stopPropagation()">
            <img id="lightboxImg" src="" alt="확대 사진" class="w-full max-h-[70vh] object-contain bg-gray-900">
            <div class="p-4 flex items-center justify-between gap-3">
                <p id="lightboxMemo" class="text-sm font-medium text-gray-800"></p>
                <button onclick="closeLightbox()" class="px-3 py-1.5 text-xs font-semibold bg-gray-100 hover:bg-gray-200 rounded-xl text-gray-700 shrink-0">닫기</button>
            </div>
        </div>
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden bg-gray-900 text-white text-xs font-medium px-4 py-2.5 rounded-full shadow-lg">
        저장되었습니다.
    </div>

    <script>
        // ============================================================
        // 1. State & Default Data
        // ============================================================
        const STORAGE_KEY = 'dayflow_planner_v1';
        const GCAL_CLIENT_ID_KEY = 'dayflow_gcal_client_id';
        const GCAL_SCOPE = 'https://www.googleapis.com/auth/calendar.readonly https://www.googleapis.com/auth/calendar.events';

        let gcalTokenClient = null;
        let gcalAccessToken = null;
        let gcalClientId = localStorage.getItem(GCAL_CLIENT_ID_KEY) || '';
        let gcalCalendars = []; // Fetched from users/me/calendarList
        let gcalSelectedCalendarIds = new Set(); // All checked by default

        const defaultCategories = [
            { id: 'work', name: '업무', icon: '💼', color: '#4F46E5', bg: '#EEF2FF' },
            { id: 'personal', name: '개인', icon: '🏠', color: '#059669', bg: '#ECFDF5' },
            { id: 'study', name: '공부', icon: '📚', color: '#D97706', bg: '#FFFBEB' },
            { id: 'health', name: '운동', icon: '💪', color: '#E11D48', bg: '#FFF1F2' },
            { id: 'etc', name: '기타', icon: '✨', color: '#64748B', bg: '#F8FAFC' }
        ];

        // 24종 톤별 확장 색상 팔레트 (소프트 파스텔 8 / 비비드·포인트 8 / 뮤트·어스·뉴트럴 8)
        const colorPaletteGroups = [
            {
                label: '소프트 파스텔',
                colors: [
                    { name: '블러시 핑크', color: '#DB2777', bg: '#FCE7F3' },
                    { name: '피치 코랄', color: '#EA580C', bg: '#FFEDD5' },
                    { name: '버터 옐로우', color: '#CA8A04', bg: '#FEF9C3' },
                    { name: '민트 그린', color: '#0D9488', bg: '#CCFBF1' },
                    { name: '세이지 그린', color: '#16A34A', bg: '#DCFCE7' },
                    { name: '스카이 블루', color: '#0284C7', bg: '#E0F2FE' },
                    { name: '라벤더', color: '#7C3AED', bg: '#EDE9FE' },
                    { name: '라일락', color: '#9333EA', bg: '#F3E8FF' }
                ]
            },
            {
                label: '비비드 · 포인트',
                colors: [
                    { name: '크림슨 레드', color: '#E11D48', bg: '#FFF1F2' },
                    { name: '선셋 오렌지', color: '#F97316', bg: '#FFF7ED' },
                    { name: '앰버 골드', color: '#D97706', bg: '#FFFBEB' },
                    { name: '에메랄드', color: '#059669', bg: '#ECFDF5' },
                    { name: '사이안 블루', color: '#0891B2', bg: '#ECFEFF' },
                    { name: '코발트 블루', color: '#2563EB', bg: '#EFF6FF' },
                    { name: '인디고', color: '#4F46E5', bg: '#EEF2FF' },
                    { name: '푸시아', color: '#C026D3', bg: '#FDF4FF' }
                ]
            },
            {
                label: '뮤트 · 어스 · 뉴트럴',
                colors: [
                    { name: '로즈우드', color: '#9F1239', bg: '#FFE4E6' },
                    { name: '테라코타', color: '#9A3412', bg: '#FFEDD5' },
                    { name: '머스타드', color: '#A16207', bg: '#FEF3C7' },
                    { name: '올리브', color: '#4D7C0F', bg: '#ECFCCB' },
                    { name: '포레스트', color: '#166534', bg: '#DCFCE7' },
                    { name: '딥 틸', color: '#115E59', bg: '#CCFBF1' },
                    { name: '슬레이트', color: '#475569', bg: '#F1F5F9' },
                    { name: '차콜', color: '#334155', bg: '#E2E8F0' }
                ]
            }
        ];

        // HEX 색상을 기반으로 조화로운 연한 파스텔 배경색을 자동 계산
        function hexToSoftBg(hex) {
            if (!hex || !/^#([0-9A-F]{6})$/i.test(hex)) return '#F3F4F6';
            const r = parseInt(hex.slice(1, 3), 16);
            const g = parseInt(hex.slice(3, 5), 16);
            const b = parseInt(hex.slice(5, 7), 16);
            // 흰색(255)과 10% 원색을 혼합해 은은한 배경 톤 생성
            const mix = (c) => Math.round(255 * 0.9 + c * 0.1);
            return `#${mix(r).toString(16).padStart(2, '0')}${mix(g).toString(16).padStart(2, '0')}${mix(b).toString(16).padStart(2, '0')}`.toUpperCase();
        }

        function formatDateKey(date) {
            const y = date.getFullYear();
            const m = String(date.getMonth() + 1).padStart(2, '0');
            const d = String(date.getDate()).padStart(2, '0');
            return `${y}-${m}-${d}`;
        }

        const today = new Date();
        const todayKey = formatDateKey(today);

        let state = {
            categories: JSON.parse(JSON.stringify(defaultCategories)),
            todos: {},       // { 'YYYY-MM-DD': [ { id, title, categoryId, completed, subtasks: [ { id, title, completed } ] } ] }
            schedules: {},   // { 'YYYY-MM-DD': [ { id, start, end, title, memo, categoryId } ] }
            accounts: {},    // { 'YYYY-MM-DD': [ { id, type: 'income'|'expense', amount, category, note } ] }
            photos: {}       // { 'YYYY-MM-DD': [ { id, dataUrl, memo, createdAt } ] }
        };

        let viewYear = today.getFullYear();
        let viewMonth = today.getMonth(); // 0-indexed
        let selectedDateKey = todayKey;
        let currentTab = 'todo';
        let selectedTodoCat = 'work';
        let selectedSchedCat = 'work';
        let todoFilterCat = 'all';
        let currentAccountType = 'expense';
        let completedAccordionOpen = false;
        let pendingPhotoDataUrl = null;

        // ============================================================
        // 2. LocalStorage Persistence & Sample Seed
        // ============================================================
        function loadState() {
            const raw = localStorage.getItem(STORAGE_KEY);
            if (raw) {
                try {
                    const parsed = JSON.parse(raw);
                    state = { ...state, ...parsed };
                    return;
                } catch (e) {
                    console.error('Failed to parse saved state:', e);
                }
            }
            // Seed sample data for first-time experience
            state.todos[todayKey] = [
                {
                    id: 'sample-1',
                    title: '주간 업무 보고서 정리',
                    categoryId: 'work',
                    completed: false,
                    subtasks: [
                        { id: 'sub-1', title: '진행 중 프로젝트 지표 취합', completed: true },
                        { id: 'sub-2', title: '다음 주 마일스톤 작성', completed: false }
                    ]
                },
                {
                    id: 'sample-2',
                    title: '저녁 장보기 및 운동',
                    categoryId: 'personal',
                    completed: false,
                    subtasks: [
                        { id: 'sub-3', title: '우유, 계란, 샐러드 구매', completed: false }
                    ]
                },
                {
                    id: 'sample-3',
                    title: '아침 스트레칭 15분',
                    categoryId: 'health',
                    completed: true,
                    subtasks: []
                }
            ];
            state.schedules[todayKey] = [
                { id: 'sc-1', start: '10:00', end: '11:30', title: '프로젝트 기획 회의', memo: '회의실 A / 발표 자료 지참', categoryId: 'work' },
                { id: 'sc-2', start: '14:00', end: '15:00', title: '치과 정기 검진', memo: '신분증 챙기기', categoryId: 'personal' },
                { id: 'sc-3', start: '19:30', end: '20:30', title: '헬스장 유산소 & 근력', memo: '', categoryId: 'health' }
            ];
            state.accounts[todayKey] = [
                { id: 'ac-1', type: 'expense', amount: 11000, category: '식비', note: '점심 김치찌개' },
                { id: 'ac-2', type: 'expense', amount: 4500, category: '카페', note: '아이스 아메리카노' }
            ];
            saveState();
        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
            } catch (e) {
                showToast('저장 공간이 부족합니다. 오래된 사진을 정리해 주세요.');
            }
        }

        function getCategory(catId) {
            return state.categories.find(c => c.id === catId) || state.categories[0];
        }

        function showToast(msg) {
            const toast = document.getElementById('toast');
            toast.textContent = msg;
            toast.classList.remove('hidden');
            clearTimeout(toast._timer);
            toast._timer = setTimeout(() => toast.classList.add('hidden'), 2200);
        }

        function formatMoney(num) {
            return Number(num || 0).toLocaleString('ko-KR') + '원';
        }

        // ============================================================
        // 3. Calendar Rendering & Navigation
        // ============================================================
        function changeMonth(delta) {
            viewMonth += delta;
            if (viewMonth < 0) {
                viewMonth = 11;
                viewYear--;
            } else if (viewMonth > 11) {
                viewMonth = 0;
                viewYear++;
            }
            renderCalendar();
            updateMonthlyAccountSummary();
        }

        function goToToday() {
            viewYear = today.getFullYear();
            viewMonth = today.getMonth();
            selectedDateKey = todayKey;
            renderAll();
        }

        function selectDate(dateKey) {
            selectedDateKey = dateKey;
            renderCalendar();
            renderWorkspace();
        }

        function renderCalendar() {
            const titleEl = document.getElementById('calendarTitle');
            titleEl.textContent = `${viewYear}년 ${viewMonth + 1}월`;

            const grid = document.getElementById('calendarGrid');
            grid.innerHTML = '';

            const firstDay = new Date(viewYear, viewMonth, 1).getDay();
            const daysInMonth = new Date(viewYear, viewMonth + 1, 0).getDate();
            const prevMonthDays = new Date(viewYear, viewMonth, 0).getDate();

            const totalCells = Math.ceil((firstDay + daysInMonth) / 7) * 7;

            for (let i = 0; i < totalCells; i++) {
                let dayNum, isCurrentMonth = true, cellYear = viewYear, cellMonth = viewMonth;
                if (i < firstDay) {
                    dayNum = prevMonthDays - firstDay + i + 1;
                    isCurrentMonth = false;
                    cellMonth = viewMonth - 1;
                    if (cellMonth < 0) { cellMonth = 11; cellYear--; }
                } else if (i >= firstDay + daysInMonth) {
                    dayNum = i - firstDay - daysInMonth + 1;
                    isCurrentMonth = false;
                    cellMonth = viewMonth + 1;
                    if (cellMonth > 11) { cellMonth = 0; cellYear++; }
                } else {
                    dayNum = i - firstDay + 1;
                }

                const key = `${cellYear}-${String(cellMonth + 1).padStart(2, '0')}-${String(dayNum).padStart(2, '0')}`;
                const isToday = key === todayKey;
                const isSelected = key === selectedDateKey;
                const dayOfWeek = i % 7;

                const dayTodos = state.todos[key] || [];
                const dayScheds = state.schedules[key] || [];
                const dayAccounts = state.accounts[key] || [];
                const dayPhotos = state.photos[key] || [];

                const expenseSum = dayAccounts.filter(a => a.type === 'expense').reduce((s, a) => s + Number(a.amount), 0);

                const cell = document.createElement('div');
                cell.className = `calendar-cell p-1.5 sm:p-2 cursor-pointer flex flex-col justify-between relative ${
                    isCurrentMonth ? 'bg-white' : 'bg-gray-50/50 text-gray-300'
                } ${isSelected ? 'ring-2 ring-inset ring-gray-900 bg-gray-50/80 z-10' : 'hover:bg-gray-50'}`;
                cell.onclick = () => {
                    if (!isCurrentMonth) {
                        viewYear = cellYear;
                        viewMonth = cellMonth;
                    }
                    selectDate(key);
                };

                // Date Number
                let numColor = isCurrentMonth ? 'text-gray-700' : 'text-gray-300';
                if (isCurrentMonth && dayOfWeek === 0) numColor = 'text-rose-500';
                if (isCurrentMonth && dayOfWeek === 6) numColor = 'text-blue-500';

                const topRow = document.createElement('div');
                topRow.className = 'flex items-center justify-between';
                topRow.innerHTML = `
                    <span class="text-xs sm:text-sm font-semibold w-6 h-6 flex items-center justify-center rounded-full ${
                        isToday ? 'bg-gray-900 text-white' : numColor
                    }">${dayNum}</span>
                    <div class="flex items-center gap-0.5">
                        ${dayPhotos.length > 0 ? `<span class="text-[10px] text-indigo-500" title="사진 ${dayPhotos.length}장">📷</span>` : ''}
                    </div>
                `;
                cell.appendChild(topRow);

                // Todo / Schedule chips (compact)
                const chipContainer = document.createElement('div');
                chipContainer.className = 'space-y-0.5 my-1 overflow-hidden';
                const activeTodos = dayTodos.filter(t => !t.completed);
                const sortedScheds = dayScheds.slice().sort((a, b) => a.start.localeCompare(b.start));

                // Show up to 3 compact chips on desktop combining schedules (Google/Timetable) and active todos
                const combinedItems = [
                    ...sortedScheds.map(s => ({ type: 'sched', data: s })),
                    ...activeTodos.map(t => ({ type: 'todo', data: t }))
                ];
                const maxChips = 3;

                combinedItems.slice(0, maxChips).forEach(entry => {
                    const chip = document.createElement('div');
                    chip.className = 'hidden sm:flex items-center gap-1 px-1.5 py-0.5 rounded text-[10px] font-medium truncate';
                    if (entry.type === 'sched') {
                        const s = entry.data;
                        const cat = getCategory(s.categoryId);
                        const baseColor = s.calendarColor || (s.googleEventId ? '#2563EB' : cat.color);
                        const softBg = s.calendarColor ? hexToSoftBg(s.calendarColor) : (s.googleEventId ? '#EFF6FF' : cat.bg);
                        chip.style.backgroundColor = softBg;
                        chip.style.color = baseColor;
                        chip.style.borderLeft = `2.5px solid ${baseColor}`;
                        chip.title = `${s.start} ${s.title}${s.calendarName ? ` (${s.calendarName})` : ''}`;
                        chip.innerHTML = `<span class="shrink-0 font-bold opacity-85">${s.start}</span><span class="truncate">${s.title}</span>`;
                    } else {
                        const t = entry.data;
                        const cat = getCategory(t.categoryId);
                        chip.style.backgroundColor = cat.bg;
                        chip.style.color = cat.color;
                        chip.title = t.title;
                        chip.innerHTML = `<span class="shrink-0">${cat.icon}</span><span class="truncate">${t.title}</span>`;
                    }
                    chipContainer.appendChild(chip);
                });

                // Dots for mobile
                if (combinedItems.length > 0) {
                    const dotRow = document.createElement('div');
                    dotRow.className = 'flex sm:hidden items-center gap-1 mt-0.5 flex-wrap';
                    combinedItems.slice(0, 4).forEach(entry => {
                        if (entry.type === 'sched') {
                            const s = entry.data;
                            const cat = getCategory(s.categoryId);
                            const dotColor = s.calendarColor || (s.googleEventId ? '#2563EB' : cat.color);
                            dotRow.innerHTML += `<span class="w-1.5 h-1.5 rounded-full" style="background:${dotColor}"></span>`;
                        } else {
                            const cat = getCategory(entry.data.categoryId);
                            dotRow.innerHTML += `<span class="w-1.5 h-1.5 rounded-full" style="background:${cat.color}"></span>`;
                        }
                    });
                    chipContainer.appendChild(dotRow);
                }

                if (combinedItems.length > maxChips) {
                    const more = document.createElement('div');
                    more.className = 'hidden sm:block text-[9px] text-gray-400 font-medium pl-1';
                    more.textContent = `+${combinedItems.length - maxChips}개 더보기`;
                    chipContainer.appendChild(more);
                }
                cell.appendChild(chipContainer);

                // Expense summary at bottom
                if (expenseSum > 0) {
                    const exp = document.createElement('div');
                    exp.className = 'text-[9px] sm:text-[10px] font-semibold text-rose-500 text-right truncate';
                    exp.textContent = `-${expenseSum.toLocaleString()}`;
                    cell.appendChild(exp);
                }

                grid.appendChild(cell);
            }
        }

        function updateMonthlyAccountSummary() {
            const prefix = `${viewYear}-${String(viewMonth + 1).padStart(2, '0')}-`;
            let income = 0, expense = 0;

            Object.keys(state.accounts).forEach(key => {
                if (key.startsWith(prefix)) {
                    state.accounts[key].forEach(item => {
                        if (item.type === 'income') income += Number(item.amount);
                        else expense += Number(item.amount);
                    });
                }
            });
            const balance = income - expense;

            document.getElementById('headerMonthLabel').textContent = `${viewYear}년 ${viewMonth + 1}월 요약`;
            document.getElementById('headerIncome').textContent = formatMoney(income);
            document.getElementById('headerExpense').textContent = formatMoney(expense);
            document.getElementById('headerBalance').textContent = formatMoney(balance);

            document.getElementById('mobileIncome').textContent = formatMoney(income);
            document.getElementById('mobileExpense').textContent = formatMoney(expense);
            document.getElementById('mobileBalance').textContent = formatMoney(balance);
            document.getElementById('accountMonthBalance').textContent = formatMoney(balance);
        }

        // ============================================================
        // 4. Right Workspace & Tabs
        // ============================================================
        function switchTab(tab) {
            currentTab = tab;
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.classList.remove('tab-active');
                btn.classList.add('text-gray-600');
            });
            const activeBtn = document.getElementById(`tab-${tab}`);
            activeBtn.classList.add('tab-active');
            activeBtn.classList.remove('text-gray-600');

            document.querySelectorAll('.tab-panel').forEach(p => p.classList.add('hidden'));
            document.getElementById(`panel-${tab}`).classList.remove('hidden');
            lucide.createIcons();
        }

        function renderWorkspace() {
            const [y, m, d] = selectedDateKey.split('-').map(Number);
            const dateObj = new Date(y, m - 1, d);
            const dayNames = ['일', '월', '화', '수', '목', '금', '토'];
            document.getElementById('selectedDateTitle').textContent = `${m}월 ${d}일 (${dayNames[dateObj.getDay()]})`;
            document.getElementById('selectedDateBadge').classList.toggle('hidden', selectedDateKey !== todayKey);

            const todos = state.todos[selectedDateKey] || [];
            const activeCount = todos.filter(t => !t.completed).length;
            const schedCount = (state.schedules[selectedDateKey] || []).length;
            document.getElementById('selectedDateSummary').textContent = `남은 할 일 ${activeCount}개 · 타임테이블 일정 ${schedCount}개`;

            renderCategorySelectors();
            renderTodos();
            renderSchedules();
            renderAccounts();
            renderPhotos();
            updateMonthlyAccountSummary();
            lucide.createIcons();
        }

        function renderCategorySelectors() {
            const todoSel = document.getElementById('todoCategorySelector');
            todoSel.innerHTML = state.categories.map(c => `
                <button type="button" onclick="selectedTodoCat='${c.id}'; renderCategorySelectors();"
                    class="flex items-center gap-1 px-2.5 py-1 rounded-full text-xs font-medium shrink-0 transition border ${
                        selectedTodoCat === c.id ? 'border-gray-900 ring-1 ring-gray-900/10 font-bold' : 'border-transparent opacity-75 hover:opacity-100'
                    }"
                    style="background:${c.bg}; color:${c.color}">
                    <span>${c.icon}</span><span>${c.name}</span>
                </button>
            `).join('');

            const schedSel = document.getElementById('schedCategorySelector');
            schedSel.innerHTML = state.categories.map(c => `
                <button type="button" onclick="selectedSchedCat='${c.id}'; renderCategorySelectors();"
                    class="flex items-center gap-1 px-2 py-1 rounded-full text-[11px] font-medium shrink-0 transition border ${
                        selectedSchedCat === c.id ? 'border-gray-900 font-bold' : 'border-transparent opacity-70 hover:opacity-100'
                    }"
                    style="background:${c.bg}; color:${c.color}">
                    <span>${c.icon}</span><span>${c.name}</span>
                </button>
            `).join('');
        }

        // ============================================================
        // 5. Hierarchical Todo List (Main + Subtasks + Completed Accordion)
        // ============================================================
        function setTodoFilter(catId) {
            todoFilterCat = catId;
            if (catId !== 'all') {
                selectedTodoCat = catId;
            }
            renderCategorySelectors();
            renderTodos();
            lucide.createIcons();
        }

        function renderTodoFilterBar() {
            const list = state.todos[selectedDateKey] || [];
            const filterBar = document.getElementById('todoFilterBar');
            const notice = document.getElementById('todoFilterNotice');
            const noticeText = document.getElementById('todoFilterNoticeText');
            if (!filterBar) return;

            const isAll = todoFilterCat === 'all';
            let html = `
                <button type="button" onclick="setTodoFilter('all')"
                    class="flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold shrink-0 transition border ${
                        isAll
                            ? 'bg-gray-900 text-white border-gray-900 shadow-sm'
                            : 'bg-white text-gray-600 border-gray-200 hover:bg-gray-50'
                    }">
                    <span>전체</span>
                    <span class="text-[10px] px-1.5 py-0.2 rounded-full ${isAll ? 'bg-white/20 text-white' : 'bg-gray-100 text-gray-500'}">${list.length}</span>
                </button>
            `;

            state.categories.forEach(c => {
                const count = list.filter(t => t.categoryId === c.id).length;
                const active = todoFilterCat === c.id;
                html += `
                    <button type="button" onclick="setTodoFilter('${c.id}')"
                        class="flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold shrink-0 transition border ${
                            active
                                ? 'border-gray-900 ring-1 ring-gray-900/15 shadow-sm'
                                : 'border-gray-200/80 bg-white hover:bg-gray-50 opacity-85 hover:opacity-100'
                        }"
                        style="${active ? `background:${c.bg}; color:${c.color};` : 'color:#4B5563;'}">
                        <span>${c.icon}</span>
                        <span>${c.name}</span>
                        <span class="text-[10px] px-1.5 rounded-full font-bold" style="${active ? `background:${c.color}; color:#FFFFFF;` : 'background:#F3F4F6; color:#6B7280;'}">${count}</span>
                    </button>
                `;
            });

            filterBar.innerHTML = html;

            if (!isAll) {
                const cat = getCategory(todoFilterCat);
                noticeText.textContent = `${cat.icon} ${cat.name} 할 일만 보고 있어요`;
                notice.classList.remove('hidden');
                notice.classList.add('flex');
            } else {
                notice.classList.add('hidden');
                notice.classList.remove('flex');
            }
        }

        function addTodo(e) {
            e.preventDefault();
            const input = document.getElementById('todoInput');
            const title = input.value.trim();
            if (!title) return;

            if (!state.todos[selectedDateKey]) state.todos[selectedDateKey] = [];
            state.todos[selectedDateKey].push({
                id: 't-' + Date.now(),
                title,
                categoryId: selectedTodoCat,
                completed: false,
                subtasks: []
            });
            input.value = '';
            saveState();
            renderCalendar();
            renderWorkspace();
        }

        function toggleTodo(todoId) {
            const list = state.todos[selectedDateKey] || [];
            const item = list.find(t => t.id === todoId);
            if (!item) return;
            item.completed = !item.completed;
            saveState();
            renderCalendar();
            renderWorkspace();
        }

        function deleteTodo(todoId) {
            state.todos[selectedDateKey] = (state.todos[selectedDateKey] || []).filter(t => t.id !== todoId);
            saveState();
            renderCalendar();
            renderWorkspace();
        }

        function addSubtask(e, todoId) {
            e.preventDefault();
            const input = document.getElementById(`subinput-${todoId}`);
            const title = input.value.trim();
            if (!title) return;
            const list = state.todos[selectedDateKey] || [];
            const item = list.find(t => t.id === todoId);
            if (!item) return;
            if (!item.subtasks) item.subtasks = [];
            item.subtasks.push({ id: 's-' + Date.now(), title, completed: false });
            input.value = '';
            saveState();
            renderWorkspace();
        }

        function toggleSubtask(todoId, subId) {
            const list = state.todos[selectedDateKey] || [];
            const item = list.find(t => t.id === todoId);
            if (!item) return;
            const sub = item.subtasks.find(s => s.id === subId);
            if (sub) sub.completed = !sub.completed;
            saveState();
            renderWorkspace();
        }

        function deleteSubtask(todoId, subId) {
            const list = state.todos[selectedDateKey] || [];
            const item = list.find(t => t.id === todoId);
            if (!item) return;
            item.subtasks = item.subtasks.filter(s => s.id !== subId);
            saveState();
            renderWorkspace();
        }

        function toggleCompletedAccordion() {
            completedAccordionOpen = !completedAccordionOpen;
            document.getElementById('completedTodoList').classList.toggle('hidden', !completedAccordionOpen);
            document.getElementById('completedChevron').classList.toggle('rotate-180', completedAccordionOpen);
        }

        function renderTodoCard(t) {
            const cat = getCategory(t.categoryId);
            const subtasksHtml = (t.subtasks || []).map(s => `
                <div class="flex items-center justify-between gap-2 pl-2 py-1 group">
                    <label class="flex items-center gap-2 cursor-pointer flex-1 min-w-0">
                        <input type="checkbox" ${s.completed ? 'checked' : ''} onchange="toggleSubtask('${t.id}', '${s.id}')"
                            class="w-3.5 h-3.5 rounded border-gray-300 text-gray-900 focus:ring-0">
                        <span class="text-xs truncate ${s.completed ? 'line-through text-gray-400' : 'text-gray-600'}">${s.title}</span>
                    </label>
                    <button onclick="deleteSubtask('${t.id}', '${s.id}')" class="opacity-0 group-hover:opacity-100 text-gray-300 hover:text-rose-500 transition">
                        <i data-lucide="x" class="w-3.5 h-3.5"></i>
                    </button>
                </div>
            `).join('');

            return `
                <div class="border border-gray-200/80 rounded-2xl p-3 bg-white hover:border-gray-300 transition ${t.completed ? 'opacity-70 bg-gray-50/70' : ''}">
                    <div class="flex items-start justify-between gap-2">
                        <label class="flex items-start gap-2.5 cursor-pointer flex-1 min-w-0">
                            <input type="checkbox" ${t.completed ? 'checked' : ''} onchange="toggleTodo('${t.id}')"
                                class="mt-0.5 w-4 h-4 rounded border-gray-300 text-gray-900 focus:ring-0">
                            <div class="min-w-0 flex-1">
                                <span class="text-sm font-semibold block break-words ${t.completed ? 'line-through text-gray-400' : 'text-gray-800'}">${t.title}</span>
                                <button type="button" onclick="event.preventDefault(); event.stopPropagation(); setTodoFilter('${cat.id}')"
                                    title="${cat.name} 할 일만 보기"
                                    class="inline-flex items-center gap-1 mt-1 px-2 py-0.5 rounded-full text-[10px] font-semibold hover:opacity-80 transition cursor-pointer"
                                    style="background:${cat.bg}; color:${cat.color}">
                                    ${cat.icon} ${cat.name}
                                </button>
                            </div>
                        </label>
                        <button onclick="deleteTodo('${t.id}')" class="p-1 text-gray-300 hover:text-rose-500 transition rounded-lg hover:bg-rose-50">
                            <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                        </button>
                    </div>

                    <!-- Subtasks -->
                    <div class="mt-2.5 ml-6 pl-2.5 border-l-2 border-gray-100 space-y-1">
                        ${subtasksHtml}
                        ${!t.completed ? `
                        <form onsubmit="addSubtask(event, '${t.id}')" class="flex items-center gap-1.5 pt-1">
                            <input id="subinput-${t.id}" type="text" placeholder="+ 세부 할 일 추가"
                                class="flex-1 text-xs bg-transparent border-b border-transparent focus:border-gray-300 focus:outline-none py-0.5 text-gray-600 placeholder-gray-400">
                            <button type="submit" class="text-[11px] font-semibold text-gray-400 hover:text-gray-800 px-1.5">추가</button>
                        </form>
                        ` : ''}
                    </div>
                </div>
            `;
        }

        function renderTodos() {
            renderTodoFilterBar();

            const list = state.todos[selectedDateKey] || [];
            const filtered = todoFilterCat === 'all'
                ? list
                : list.filter(t => t.categoryId === todoFilterCat);

            const active = filtered.filter(t => !t.completed);
            const completed = filtered.filter(t => t.completed);

            const activeEl = document.getElementById('activeTodoList');
            if (active.length === 0) {
                const emptyMsg = todoFilterCat === 'all'
                    ? '등록된 할 일이 없습니다.<br>위에서 새로운 할 일을 추가해보세요!'
                    : `선택한 카테고리(<b>${getCategory(todoFilterCat).name}</b>)의 남은 할 일이 없습니다.`;
                activeEl.innerHTML = `<div class="text-center py-8 text-gray-400 text-xs bg-gray-50/50 rounded-2xl border border-dashed border-gray-200">${emptyMsg}</div>`;
            } else {
                activeEl.innerHTML = active.map(renderTodoCard).join('');
            }

            const compSection = document.getElementById('completedTodoSection');
            if (completed.length > 0) {
                compSection.classList.remove('hidden');
                document.getElementById('completedCount').textContent = completed.length;
                document.getElementById('completedTodoList').innerHTML = completed.map(renderTodoCard).join('');
                document.getElementById('completedTodoList').classList.toggle('hidden', !completedAccordionOpen);
            } else {
                compSection.classList.add('hidden');
            }
        }

        // ============================================================
        // 6. Daily Timetable
        // ============================================================
        function addSchedule(e) {
            e.preventDefault();
            const start = document.getElementById('schedStart').value;
            const end = document.getElementById('schedEnd').value;
            const title = document.getElementById('schedTitle').value.trim();
            const memo = document.getElementById('schedMemo').value.trim();
            if (!title) return;

            if (!state.schedules[selectedDateKey]) state.schedules[selectedDateKey] = [];
            state.schedules[selectedDateKey].push({
                id: 'sc-' + Date.now(),
                start, end, title, memo,
                categoryId: selectedSchedCat
            });
            state.schedules[selectedDateKey].sort((a, b) => a.start.localeCompare(b.start));

            document.getElementById('schedTitle').value = '';
            document.getElementById('schedMemo').value = '';
            saveState();
            renderCalendar();
            renderWorkspace();
        }

        function deleteSchedule(id) {
            state.schedules[selectedDateKey] = (state.schedules[selectedDateKey] || []).filter(s => s.id !== id);
            saveState();
            renderCalendar();
            renderWorkspace();
        }

        function renderSchedules() {
            const list = (state.schedules[selectedDateKey] || []).slice().sort((a, b) => a.start.localeCompare(b.start));
            const el = document.getElementById('scheduleTimeline');
            if (list.length === 0) {
                el.innerHTML = `<div class="text-center py-8 text-gray-400 text-xs bg-gray-50/50 rounded-2xl border border-dashed border-gray-200">시간별 일정이 없습니다.</div>`;
                return;
            }
            el.innerHTML = list.map(s => {
                const cat = getCategory(s.categoryId);
                const accentColor = s.calendarColor || (s.googleEventId ? '#2563EB' : cat.color);
                const cardBg = s.calendarColor ? hexToSoftBg(s.calendarColor) : (s.googleEventId ? '#EFF6FF' : `${cat.bg}80`);
                return `
                    <div class="flex gap-3 items-stretch group">
                        <div class="w-14 text-right shrink-0 pt-2">
                            <div class="text-xs font-bold text-gray-800">${s.start}</div>
                            <div class="text-[10px] text-gray-400">${s.end}</div>
                        </div>
                        <div class="relative flex-1 rounded-2xl p-3 border border-gray-200/70 transition hover:shadow-sm" style="background:${cardBg}; border-left: 4px solid ${accentColor}">
                            <div class="flex items-start justify-between gap-2">
                                <div>
                                    <div class="flex items-center gap-1.5 flex-wrap">
                                        <span class="text-xs">${cat.icon}</span>
                                        <span class="text-sm font-bold text-gray-900">${s.title}</span>
                                        ${s.googleEventId ? `<span class="text-[9px] font-semibold px-1.5 py-0.5 rounded bg-white/90 border border-gray-200/80" style="color:${accentColor}">${s.calendarName ? s.calendarName : 'Google'}</span>` : ''}
                                    </div>
                                    ${s.memo ? `<p class="text-xs text-gray-500 mt-1">${s.memo}</p>` : ''}
                                </div>
                                <div class="flex items-center gap-1 shrink-0">
                                    <button onclick="addSingleScheduleToGoogle('${s.id}')" title="구글 캘린더에 추가" class="p-1 text-gray-400 hover:text-blue-600 transition rounded-lg hover:bg-blue-50">
                                        <i data-lucide="calendar-plus" class="w-3.5 h-3.5"></i>
                                    </button>
                                    <button onclick="deleteSchedule('${s.id}')" class="opacity-0 group-hover:opacity-100 p-1 text-gray-400 hover:text-rose-500 transition rounded-lg hover:bg-rose-50">
                                        <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        // ============================================================
        // 7. Account Book
        // ============================================================
        function setAccountType(type) {
            currentAccountType = type;
            const expBtn = document.getElementById('type-expense');
            const incBtn = document.getElementById('type-income');
            if (type === 'expense') {
                expBtn.className = 'py-1.5 rounded-lg text-xs font-bold bg-rose-500 text-white transition';
                incBtn.className = 'py-1.5 rounded-lg text-xs font-bold text-gray-500 hover:bg-gray-50 transition';
            } else {
                incBtn.className = 'py-1.5 rounded-lg text-xs font-bold bg-emerald-500 text-white transition';
                expBtn.className = 'py-1.5 rounded-lg text-xs font-bold text-gray-500 hover:bg-gray-50 transition';
            }
        }

        function addAccountEntry(e) {
            e.preventDefault();
            const amount = Number(document.getElementById('accAmount').value);
            const category = document.getElementById('accCategory').value;
            const note = document.getElementById('accNote').value.trim();
            if (!amount || !note) return;

            if (!state.accounts[selectedDateKey]) state.accounts[selectedDateKey] = [];
            state.accounts[selectedDateKey].push({
                id: 'ac-' + Date.now(),
                type: currentAccountType,
                amount, category, note
            });

            document.getElementById('accAmount').value = '';
            document.getElementById('accNote').value = '';
            saveState();
            renderCalendar();
            renderWorkspace();
        }

        function deleteAccountEntry(id) {
            state.accounts[selectedDateKey] = (state.accounts[selectedDateKey] || []).filter(a => a.id !== id);
            saveState();
            renderCalendar();
            renderWorkspace();
        }

        function renderAccounts() {
            const list = state.accounts[selectedDateKey] || [];
            const dInc = list.filter(a => a.type === 'income').reduce((s, a) => s + Number(a.amount), 0);
            const dExp = list.filter(a => a.type === 'expense').reduce((s, a) => s + Number(a.amount), 0);
            document.getElementById('dailyIncome').textContent = formatMoney(dInc);
            document.getElementById('dailyExpense').textContent = formatMoney(dExp);

            const el = document.getElementById('accountList');
            if (list.length === 0) {
                el.innerHTML = `<div class="text-center py-6 text-gray-400 text-xs bg-gray-50/50 rounded-2xl border border-dashed border-gray-200">이날의 수입/지출 내역이 없습니다.</div>`;
                return;
            }
            el.innerHTML = list.map(a => `
                <div class="flex items-center justify-between bg-white border border-gray-200/80 rounded-2xl px-3.5 py-2.5 group">
                    <div class="min-w-0">
                        <div class="flex items-center gap-2">
                            <span class="text-[10px] font-semibold px-2 py-0.5 rounded-full bg-gray-100 text-gray-600">${a.category}</span>
                            <span class="text-sm font-medium text-gray-800 truncate">${a.note}</span>
                        </div>
                    </div>
                    <div class="flex items-center gap-2 shrink-0">
                        <span class="text-sm font-bold ${a.type === 'income' ? 'text-emerald-600' : 'text-rose-500'}">
                            ${a.type === 'income' ? '+' : '-'}${formatMoney(a.amount)}
                        </span>
                        <button onclick="deleteAccountEntry('${a.id}')" class="opacity-0 group-hover:opacity-100 text-gray-300 hover:text-rose-500 transition">
                            <i data-lucide="x" class="w-4 h-4"></i>
                        </button>
                    </div>
                </div>
            `).join('');
        }

        // ============================================================
        // 8. Photo Log (Drag & Drop + Lightbox)
        // ============================================================
        function handleDragOver(e) {
            e.preventDefault();
            document.getElementById('photoDropzone').classList.add('border-gray-900', 'bg-gray-100');
        }
        function handleDragLeave() {
            document.getElementById('photoDropzone').classList.remove('border-gray-900', 'bg-gray-100');
        }
        function handleDrop(e) {
            e.preventDefault();
            handleDragLeave();
            const file = e.dataTransfer.files[0];
            if (file && file.type.startsWith('image/')) processImageFile(file);
        }
        function handlePhotoSelect(e) {
            const file = e.target.files[0];
            if (file) processImageFile(file);
            e.target.value = '';
        }

        function processImageFile(file) {
            const reader = new FileReader();
            reader.onload = function(evt) {
                const img = new Image();
                img.onload = function() {
                    // Resize large images on canvas to keep localStorage fast and safe
                    const maxDim = 900;
                    let width = img.width;
                    let height = img.height;
                    if (width > maxDim || height > maxDim) {
                        if (width > height) {
                            height = Math.round((height * maxDim) / width);
                            width = maxDim;
                        } else {
                            width = Math.round((width * maxDim) / height);
                            height = maxDim;
                        }
                    }
                    const canvas = document.createElement('canvas');
                    canvas.width = width;
                    canvas.height = height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);
                    pendingPhotoDataUrl = canvas.toDataURL('image/jpeg', 0.8);
                    document.getElementById('pendingPhotoImg').src = pendingPhotoDataUrl;
                    document.getElementById('photoPreviewModalArea').classList.remove('hidden');
                };
                img.src = evt.target.result;
            };
            reader.readAsDataURL(file);
        }

        function cancelPendingPhoto() {
            pendingPhotoDataUrl = null;
            document.getElementById('photoMemoInput').value = '';
            document.getElementById('photoPreviewModalArea').classList.add('hidden');
        }

        function savePendingPhoto() {
            if (!pendingPhotoDataUrl) return;
            const memo = document.getElementById('photoMemoInput').value.trim();
            if (!state.photos[selectedDateKey]) state.photos[selectedDateKey] = [];
            state.photos[selectedDateKey].push({
                id: 'ph-' + Date.now(),
                dataUrl: pendingPhotoDataUrl,
                memo: memo || '오늘의 기록',
                createdAt: new Date().toLocaleTimeString('ko-KR', { hour: '2-digit', minute: '2-digit' })
            });
            cancelPendingPhoto();
            saveState();
            renderCalendar();
            renderWorkspace();
            showToast('사진이 저장되었습니다.');
        }

        function deletePhoto(id) {
            state.photos[selectedDateKey] = (state.photos[selectedDateKey] || []).filter(p => p.id !== id);
            saveState();
            renderCalendar();
            renderWorkspace();
        }

        function openLightbox(dataUrl, memo) {
            document.getElementById('lightboxImg').src = dataUrl;
            document.getElementById('lightboxMemo').textContent = memo;
            document.getElementById('lightboxModal').classList.remove('hidden');
            document.getElementById('lightboxModal').classList.add('flex');
        }

        function closeLightbox() {
            document.getElementById('lightboxModal').classList.add('hidden');
            document.getElementById('lightboxModal').classList.remove('flex');
        }

        function renderPhotos() {
            const list = state.photos[selectedDateKey] || [];
            const gallery = document.getElementById('photoGallery');
            if (list.length === 0) {
                gallery.innerHTML = `<div class="col-span-2 text-center py-6 text-gray-400 text-xs">아직 기록된 사진이 없습니다.</div>`;
                return;
            }
            gallery.innerHTML = list.map(p => `
                <div class="relative rounded-2xl overflow-hidden border border-gray-200 bg-white group shadow-sm">
                    <img src="${p.dataUrl}" alt="${p.memo}" onclick="openLightbox('${p.dataUrl}', '${p.memo.replace(/'/g, "\\'")}')"
                         class="w-full h-32 object-cover cursor-pointer hover:scale-105 transition duration-300">
                    <button onclick="deletePhoto('${p.id}')" class="absolute top-2 right-2 w-6 h-6 rounded-full bg-black/60 text-white flex items-center justify-center opacity-0 group-hover:opacity-100 transition hover:bg-rose-600">
                        <i data-lucide="x" class="w-3.5 h-3.5"></i>
                    </button>
                    <div class="p-2">
                        <p class="text-xs font-medium text-gray-700 truncate">${p.memo}</p>
                        <p class="text-[10px] text-gray-400">${p.createdAt}</p>
                    </div>
                </div>
            `).join('');
        }

        // ============================================================
        // 9. Category Customization Modal
        // ============================================================
        function openCategoryModal() {
            const body = document.getElementById('categoryModalBody');
            body.innerHTML = state.categories.map((c, idx) => `
                <div class="p-3.5 rounded-2xl border border-gray-200/90 bg-gray-50/50 space-y-3">
                    <!-- 아이콘 · 이름 · 현재 색상 미리보기 배지 -->
                    <div class="flex items-center gap-2">
                        <input type="text" value="${c.icon}" maxlength="2" onchange="updateCategory(${idx}, 'icon', this.value)"
                            class="w-10 text-center bg-white border border-gray-200 rounded-xl py-1.5 text-base focus:outline-none focus:border-gray-400">
                        <input type="text" value="${c.name}" onchange="updateCategory(${idx}, 'name', this.value)"
                            class="flex-1 bg-white border border-gray-200 rounded-xl px-3 py-1.5 text-sm font-semibold focus:outline-none focus:border-gray-400">
                        <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-[11px] font-semibold shrink-0 border"
                              style="background:${c.bg}; color:${c.color}; border-color:${c.color}33">
                            <span>${c.icon}</span><span>${c.name}</span>
                        </span>
                    </div>

                    <!-- 톤별 24종 프리셋 팔레트 -->
                    <div class="space-y-2.5 pt-1">
                        ${colorPaletteGroups.map(group => `
                            <div class="space-y-1.5">
                                <p class="text-[10px] font-semibold text-gray-400 tracking-wide">${group.label}</p>
                                <div class="flex items-center gap-1.5 flex-wrap">
                                    ${group.colors.map(preset => {
                                        const isSelected = c.color.toUpperCase() === preset.color.toUpperCase();
                                        return `
                                            <button type="button"
                                                title="${preset.name} (${preset.color})"
                                                onclick="updateCategoryColor(${idx}, '${preset.color}', '${preset.bg}')"
                                                class="w-6 h-6 rounded-full border-2 transition flex items-center justify-center ${
                                                    isSelected ? 'border-gray-900 scale-110 shadow-sm' : 'border-white hover:scale-110 shadow-sm'
                                                }"
                                                style="background:${preset.color}">
                                                ${isSelected ? '<span class="w-1.5 h-1.5 rounded-full bg-white"></span>' : ''}
                                            </button>
                                        `;
                                    }).join('')}
                                </div>
                            </div>
                        `).join('')}
                    </div>

                    <!-- 직접 색상 선택 (Color Picker) & HEX 코드 표시 -->
                    <div class="flex items-center justify-between gap-2 pt-2 border-t border-gray-200/70">
                        <label class="inline-flex items-center gap-2 text-xs font-medium text-gray-600 cursor-pointer">
                            <input type="color" value="${c.color}"
                                onchange="updateCategoryCustomColor(${idx}, this.value)"
                                class="w-7 h-7 rounded-lg border border-gray-200 cursor-pointer bg-white p-0.5">
                            <span>직접 색상 선택</span>
                        </label>
                        <span class="font-mono text-[11px] font-semibold px-2.5 py-1 rounded-lg bg-white border border-gray-200 text-gray-700">
                            ${c.color.toUpperCase()}
                        </span>
                    </div>
                </div>
            `).join('');
            document.getElementById('categoryModal').classList.remove('hidden');
            document.getElementById('categoryModal').classList.add('flex');
        }

        function closeCategoryModal() {
            document.getElementById('categoryModal').classList.add('hidden');
            document.getElementById('categoryModal').classList.remove('flex');
            renderAll();
        }

        function updateCategory(idx, field, val) {
            state.categories[idx][field] = val || state.categories[idx][field];
            saveState();
            openCategoryModal();
            renderAll();
        }

        function updateCategoryColor(idx, color, bg) {
            state.categories[idx].color = color.toUpperCase();
            state.categories[idx].bg = bg;
            saveState();
            openCategoryModal();
            renderAll();
        }

        function updateCategoryCustomColor(idx, hex) {
            const upperHex = hex.toUpperCase();
            state.categories[idx].color = upperHex;
            state.categories[idx].bg = hexToSoftBg(upperHex);
            saveState();
            openCategoryModal();
            renderAll();
        }

        // ============================================================
        // 9-1. Google Calendar API + OAuth 2.0 Integration
        // ============================================================
        function openGoogleModal() {
            document.getElementById('gcalClientIdInput').value = gcalClientId;
            document.getElementById('currentOriginLabel').textContent = window.location.origin || 'http://localhost';
            updateGoogleStatusUI();
            document.getElementById('googleModal').classList.remove('hidden');
            document.getElementById('googleModal').classList.add('flex');
            lucide.createIcons();
        }

        function closeGoogleModal() {
            document.getElementById('googleModal').classList.add('hidden');
            document.getElementById('googleModal').classList.remove('flex');
        }

        function saveGoogleClientId() {
            const val = document.getElementById('gcalClientIdInput').value.trim();
            gcalClientId = val;
            localStorage.setItem(GCAL_CLIENT_ID_KEY, val);
            gcalTokenClient = null;
            showToast(val ? 'Client ID가 저장되었습니다.' : 'Client ID가 초기화되었습니다.');
        }

        function updateGoogleStatusUI() {
            const connected = Boolean(gcalAccessToken);
            const headerBadge = document.getElementById('gcalHeaderBadge');
            const dot = document.getElementById('gcalStatusDot');
            const text = document.getElementById('gcalStatusText');
            const sub = document.getElementById('gcalStatusSub');
            const badge = document.getElementById('gcalStatusBadge');

            if (connected) {
                headerBadge.className = 'inline-flex items-center gap-1 px-1.5 py-0.5 rounded-full text-[10px] font-bold bg-emerald-50 text-emerald-600';
                headerBadge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>연결됨';
                dot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-500';
                text.textContent = 'Google 캘린더 연결됨';
                sub.textContent = '양방향 실시간 동기화를 사용할 수 있습니다.';
                badge.className = 'text-[10px] font-bold px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-700';
                badge.textContent = '연결됨';
            } else {
                headerBadge.className = 'inline-flex items-center gap-1 px-1.5 py-0.5 rounded-full text-[10px] font-bold bg-gray-100 text-gray-500';
                headerBadge.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-gray-400"></span>미연결';
                dot.className = 'w-2.5 h-2.5 rounded-full bg-gray-400';
                text.textContent = '미연결 상태';
                sub.textContent = 'Client ID를 입력하고 로그인해 주세요.';
                badge.className = 'text-[10px] font-bold px-2.5 py-1 rounded-full bg-gray-200 text-gray-600';
                badge.textContent = '미연결';
            }
        }

        function ensureGoogleTokenClient() {
            if (!gcalClientId) {
                showToast('먼저 OAuth 2.0 Client ID를 입력하고 저장해 주세요.');
                return false;
            }
            if (!window.google || !google.accounts || !google.accounts.oauth2) {
                showToast('Google 로그인 라이브러리를 불러오는 중입니다. 잠시 후 다시 시도해 주세요.');
                return false;
            }
            if (!gcalTokenClient) {
                gcalTokenClient = google.accounts.oauth2.initTokenClient({
                    client_id: gcalClientId,
                    scope: GCAL_SCOPE,
                    callback: async (response) => {
                        if (response.error) {
                            showToast('Google 로그인에 실패했습니다: ' + response.error);
                            return;
                        }
                        gcalAccessToken = response.access_token;
                        updateGoogleStatusUI();
                        showToast('Google 캘린더에 연결되었습니다.');
                        await fetchGoogleCalendarList();
                    }
                });
            }
            return true;
        }

        function connectGoogleCalendar() {
            const inputVal = document.getElementById('gcalClientIdInput').value.trim();
            if (inputVal && inputVal !== gcalClientId) {
                gcalClientId = inputVal;
                localStorage.setItem(GCAL_CLIENT_ID_KEY, inputVal);
                gcalTokenClient = null;
            }
            if (!ensureGoogleTokenClient()) return;
            gcalTokenClient.requestAccessToken({ prompt: gcalAccessToken ? '' : 'consent' });
        }

        function disconnectGoogleCalendar() {
            if (gcalAccessToken && window.google?.accounts?.oauth2) {
                google.accounts.oauth2.revoke(gcalAccessToken, () => {});
            }
            gcalAccessToken = null;
            gcalCalendars = [];
            gcalSelectedCalendarIds.clear();
            renderGcalCalendarList();
            updateGoogleStatusUI();
            showToast('Google 캘린더 연결이 해제되었습니다.');
        }

        async function fetchGoogleCalendarList() {
            if (!gcalAccessToken) return [];
            const url = 'https://www.googleapis.com/calendar/v3/users/me/calendarList';
            try {
                const res = await fetch(url, {
                    headers: { Authorization: `Bearer ${gcalAccessToken}` }
                });
                if (!res.ok) throw new Error('캘린더 목록 조회 오류 (' + res.status + ')');
                const data = await res.json();
                gcalCalendars = data.items || [];
                // Default: check all calendars
                gcalSelectedCalendarIds = new Set(gcalCalendars.map(c => c.id));
                renderGcalCalendarList();
                return gcalCalendars;
            } catch (err) {
                console.error(err);
                showToast('캘린더 목록을 불러오지 못했습니다. 다시 로그인해 주세요.');
                return [];
            }
        }

        function renderGcalCalendarList() {
            const container = document.getElementById('gcalCalendarListContainer');
            const listEl = document.getElementById('gcalCalendarList');
            const countEl = document.getElementById('gcalCalendarCount');
            if (!container || !listEl || !countEl) return;

            if (!gcalAccessToken || gcalCalendars.length === 0) {
                container.classList.add('hidden');
                listEl.innerHTML = '';
                countEl.textContent = '0';
                return;
            }

            container.classList.remove('hidden');
            countEl.textContent = gcalCalendars.length;

            listEl.innerHTML = gcalCalendars.map(cal => {
                const checked = gcalSelectedCalendarIds.has(cal.id);
                const dotColor = cal.backgroundColor || '#3B82F6';
                const tag = cal.primary ? '기본' : (cal.accessRole === 'owner' ? '보조' : '공유');
                const safeId = cal.id.replace(/'/g, "\\'");
                return `
                    <label class="flex items-center justify-between gap-2 px-3 py-2 rounded-xl border border-gray-200/80 bg-gray-50/60 hover:bg-gray-100/70 cursor-pointer transition">
                        <div class="flex items-center gap-2 min-w-0">
                            <input type="checkbox" ${checked ? 'checked' : ''} onchange="toggleGcalCalendar('${safeId}', this.checked)"
                                class="w-3.5 h-3.5 rounded border-gray-300 text-blue-600 focus:ring-0">
                            <span class="w-2.5 h-2.5 rounded-full shrink-0" style="background:${dotColor}"></span>
                            <span class="text-xs font-medium text-gray-800 truncate">${cal.summary || '(이름 없음)'}</span>
                        </div>
                        <span class="text-[10px] font-semibold px-1.5 py-0.5 rounded bg-white border border-gray-200 text-gray-500 shrink-0">${tag}</span>
                    </label>
                `;
            }).join('');
        }

        function toggleGcalCalendar(calId, isChecked) {
            if (isChecked) gcalSelectedCalendarIds.add(calId);
            else gcalSelectedCalendarIds.delete(calId);
        }

        function toggleAllGcalCalendars(checkAll) {
            if (checkAll) {
                gcalSelectedCalendarIds = new Set(gcalCalendars.map(c => c.id));
            } else {
                gcalSelectedCalendarIds.clear();
            }
            renderGcalCalendarList();
        }

        async function importFromGoogleCalendar() {
            if (!gcalAccessToken) {
                showToast('먼저 Google 로그인 / 연결을 진행해 주세요.');
                return;
            }

            if (gcalCalendars.length === 0) {
                await fetchGoogleCalendarList();
            }

            const targetCalendars = gcalCalendars.filter(c => gcalSelectedCalendarIds.has(c.id));
            if (targetCalendars.length === 0) {
                showToast('가져올 캘린더를 최소 1개 이상 선택해 주세요.');
                return;
            }

            const timeMin = new Date(viewYear, viewMonth, 1, 0, 0, 0).toISOString();
            const timeMax = new Date(viewYear, viewMonth + 1, 1, 0, 0, 0).toISOString();

            let totalAdded = 0;
            let totalFetched = 0;

            try {
                for (const cal of targetCalendars) {
                    const url = `https://www.googleapis.com/calendar/v3/calendars/${encodeURIComponent(cal.id)}/events?singleEvents=true&orderBy=startTime&timeMin=${encodeURIComponent(timeMin)}&timeMax=${encodeURIComponent(timeMax)}`;
                    const res = await fetch(url, {
                        headers: { Authorization: `Bearer ${gcalAccessToken}` }
                    });
                    if (!res.ok) {
                        console.warn(`캘린더 조회 실패 (${cal.summary}):`, res.status);
                        continue;
                    }
                    const data = await res.json();
                    const events = data.items || [];

                    events.forEach(ev => {
                        if (ev.status === 'cancelled') return;
                        totalFetched++;
                        let dateKey, startTime, endTime;
                        if (ev.start?.dateTime) {
                            const s = new Date(ev.start.dateTime);
                            const e = ev.end?.dateTime ? new Date(ev.end.dateTime) : new Date(s.getTime() + 3600000);
                            dateKey = formatDateKey(s);
                            startTime = `${String(s.getHours()).padStart(2, '0')}:${String(s.getMinutes()).padStart(2, '0')}`;
                            endTime = `${String(e.getHours()).padStart(2, '0')}:${String(e.getMinutes()).padStart(2, '0')}`;
                        } else if (ev.start?.date) {
                            dateKey = ev.start.date;
                            startTime = '09:00';
                            endTime = '10:00';
                        } else {
                            return;
                        }

                        if (!state.schedules[dateKey]) state.schedules[dateKey] = [];
                        // Deduplicate using event id + calendarId (and legacy googleEventId match)
                        const exists = state.schedules[dateKey].some(
                            item => item.googleEventId === ev.id && (!item.googleCalendarId || item.googleCalendarId === cal.id)
                        );
                        if (!exists) {
                            state.schedules[dateKey].push({
                                id: 'sc-g-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
                                googleEventId: ev.id,
                                googleCalendarId: cal.id,
                                calendarName: cal.summary || 'Google',
                                calendarColor: cal.backgroundColor || '#2563EB',
                                start: startTime,
                                end: endTime,
                                title: ev.summary || '(제목 없음)',
                                memo: ev.description || '',
                                categoryId: state.categories[0]?.id || 'work'
                            });
                            totalAdded++;
                        }
                    });
                }

                saveState();
                renderAll();
                if (totalAdded > 0) {
                    showToast(`총 ${targetCalendars.length}개 캘린더에서 ${totalAdded}개의 일정을 불러왔습니다.`);
                } else {
                    const names = targetCalendars.map(c => c.summary || '이름 없음').slice(0, 3).join(', ');
                    const suffix = targetCalendars.length > 3 ? ` 외 ${targetCalendars.length - 3}개` : '';
                    showToast(`총 ${targetCalendars.length}개 캘린더(${names}${suffix}) 확인 완료: 새 일정이 없습니다.`);
                }
            } catch (err) {
                console.error(err);
                showToast('일정을 가져오지 못했습니다. 다시 로그인해 주세요.');
            }
        }

        async function pushScheduleToGoogle(dateKey, sched) {
            const startIso = `${dateKey}T${sched.start}:00+09:00`;
            const endIso = `${dateKey}T${sched.end}:00+09:00`;
            const body = {
                summary: sched.title,
                description: sched.memo || '',
                start: { dateTime: startIso, timeZone: 'Asia/Seoul' },
                end: { dateTime: endIso, timeZone: 'Asia/Seoul' }
            };
            const res = await fetch('https://www.googleapis.com/calendar/v3/calendars/primary/events', {
                method: 'POST',
                headers: {
                    Authorization: `Bearer ${gcalAccessToken}`,
                    'Content-Type': 'application/json'
                },
                body: JSON.stringify(body)
            });
            if (!res.ok) throw new Error('등록 실패 (' + res.status + ')');
            const created = await res.json();
            sched.googleEventId = created.id;
            return created;
        }

        async function exportSelectedDateToGoogle() {
            if (!gcalAccessToken) {
                showToast('먼저 Google 로그인 / 연결을 진행해 주세요.');
                return;
            }
            const list = state.schedules[selectedDateKey] || [];
            const targets = list.filter(s => !s.googleEventId);
            if (targets.length === 0) {
                showToast('내보낼 새로운 타임테이블 일정이 없습니다.');
                return;
            }
            let count = 0;
            try {
                for (const s of targets) {
                    await pushScheduleToGoogle(selectedDateKey, s);
                    count++;
                }
                saveState();
                renderWorkspace();
                showToast(`${count}개의 일정을 구글 캘린더로 내보냈습니다.`);
            } catch (err) {
                console.error(err);
                showToast('일정 내보내기 중 오류가 발생했습니다.');
            }
        }

        async function addSingleScheduleToGoogle(schedId) {
            const list = state.schedules[selectedDateKey] || [];
            const sched = list.find(s => s.id === schedId);
            if (!sched) return;

            if (gcalAccessToken) {
                try {
                    await pushScheduleToGoogle(selectedDateKey, sched);
                    saveState();
                    renderWorkspace();
                    showToast('구글 캘린더에 일정이 추가되었습니다.');
                } catch (err) {
                    console.error(err);
                    showToast('구글 캘린더 추가에 실패했습니다.');
                }
            } else {
                // Fallback: open pre-filled Google Calendar web URL
                const compactDate = selectedDateKey.replace(/-/g, '');
                const startT = sched.start.replace(':', '') + '00';
                const endT = sched.end.replace(':', '') + '00';
                const url = `https://calendar.google.com/calendar/render?action=TEMPLATE&text=${encodeURIComponent(sched.title)}&dates=${compactDate}T${startT}/${compactDate}T${endT}&details=${encodeURIComponent(sched.memo || '')}`;
                window.open(url, '_blank', 'noopener');
            }
        }

        // ============================================================
        // 10. Init
        // ============================================================
        function renderAll() {
            try { renderCalendar(); } catch (e) { console.error('Calendar render error:', e); }
            try { renderWorkspace(); } catch (e) { console.error('Workspace render error:', e); }
            try { updateGoogleStatusUI(); } catch (e) { console.error('Google UI error:', e); }
        }

        document.addEventListener('DOMContentLoaded', () => {
            try { loadState(); } catch (e) { console.error('Load state error:', e); }
            renderAll();
            try {
                if (window.lucide && typeof lucide.createIcons === 'function') {
                    lucide.createIcons();
                }
            } catch (e) {
                console.error('Lucide icon error:', e);
            }
        });
    </script>
</body>
</html>
