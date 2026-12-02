```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Yoon's Test (26.11) 영어 단어 학습기</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Noto Sans KR -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+KR:wght@400;500;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', 'Noto Sans KR', sans-serif;
      -webkit-tap-highlight-color: transparent;
    }
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      20%, 60% { transform: translateX(-6px); }
      40%, 80% { transform: translateX(6px); }
    }
    .animate-shake {
      animation: shake 0.35s ease-in-out;
    }
    @keyframes popIn {
      0% { opacity: 0; transform: scale(0.96) translateY(6px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }
    .animate-pop {
      animation: popIn 0.25s ease-out forwards;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col selection:bg-indigo-100 selection:text-indigo-900">

  <!-- 상단 헤더 & 네비게이션 -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
    <div class="max-w-4xl mx-auto px-4 py-3 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-extrabold text-lg shadow-sm">
            Y
          </div>
          <div>
            <h1 class="text-base sm:text-lg font-extrabold text-slate-900 leading-tight">Yoon's Test (26.11)</h1>
            <p class="text-xs text-slate-500">통합 스마트 영단어 학습기 (총 256단어)</p>
          </div>
        </div>
        <!-- 오답 배지 (모바일 표시용) -->
        <span id="headerWrongBadgeMobile" class="sm:hidden inline-flex items-center px-2.5 py-1 rounded-full text-xs font-bold bg-rose-50 text-rose-600 border border-rose-200">
          오답 0개
        </span>
      </div>

      <!-- 메인 탭 버튼 -->
      <nav class="grid grid-cols-3 gap-1.5 bg-slate-100 p-1 rounded-xl">
        <button id="tabBtnQuiz" onclick="switchTab('quiz')" class="tab-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-bold transition-all bg-white text-indigo-600 shadow-sm">
          단어 테스트
        </button>
        <button id="tabBtnWrong" onclick="switchTab('wrong')" class="tab-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-slate-900 flex items-center justify-center gap-1.5">
          <span>오답노트</span>
          <span id="tabWrongCount" class="px-1.5 py-0.5 text-[11px] rounded-full bg-rose-100 text-rose-600 font-extrabold">0</span>
        </button>
        <button id="tabBtnList" onclick="switchTab('list')" class="tab-btn px-3 py-2 rounded-lg text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-slate-900">
          전체 단어장
        </button>
      </nav>
    </div>
  </header>

  <!-- 메인 컨텐츠 영역 -->
  <main class="flex-1 max-w-4xl w-full mx-auto px-4 py-6">

    <!-- ========================================== -->
    <!-- 1. 단어 테스트 탭 (SETUP / ACTIVE / RESULT) -->
    <!-- ========================================== -->
    <section id="viewQuiz" class="space-y-6">

      <!-- 1-A. 테스트 설정 화면 -->
      <div id="quizSetupPanel" class="bg-white rounded-2xl border border-slate-200 shadow-sm p-5 sm:p-7 space-y-6 animate-pop">
        <div class="border-b border-slate-100 pb-4 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
          <div>
            <h2 class="text-xl font-extrabold text-slate-900">학습 설정</h2>
            <p class="text-sm text-slate-500 mt-1">출제 방식과 문항 수를 선택한 뒤 테스트를 시작하세요.</p>
          </div>
          <span class="inline-flex items-center self-start sm:self-center px-3 py-1 rounded-full text-xs font-bold bg-indigo-50 text-indigo-700 border border-indigo-100">
            전체 단어 풀: 256개
          </span>
        </div>

        <!-- 출제 방향 선택 -->
        <div class="space-y-2.5">
          <label class="text-sm font-bold text-slate-700 block">1. 문제 유형 선택</label>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <label class="cursor-pointer">
              <input type="radio" name="studyMode" value="en2ko" class="peer sr-only" checked />
              <div class="p-4 rounded-xl border-2 border-slate-200 peer-checked:border-indigo-600 peer-checked:bg-indigo-50/50 transition-all h-full">
                <div class="font-bold text-slate-900 text-sm sm:text-base">영단어 → 뜻 쓰기</div>
                <p class="text-xs text-slate-500 mt-1">영어 단어를 보고 한글 뜻을 입력합니다.</p>
              </div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="studyMode" value="ko2en" class="peer sr-only" />
              <div class="p-4 rounded-xl border-2 border-slate-200 peer-checked:border-indigo-600 peer-checked:bg-indigo-50/50 transition-all h-full">
                <div class="font-bold text-slate-900 text-sm sm:text-base">뜻 → 영단어 쓰기</div>
                <p class="text-xs text-slate-500 mt-1">한글 뜻을 보고 영어 스펠링을 입력합니다.</p>
              </div>
            </label>
            <label class="cursor-pointer">
              <input type="radio" name="studyMode" value="mixed" class="peer sr-only" />
              <div class="p-4 rounded-xl border-2 border-slate-200 peer-checked:border-indigo-600 peer-checked:bg-indigo-50/50 transition-all h-full">
                <div class="font-bold text-slate-900 text-sm sm:text-base">혼합 모드 (랜덤)</div>
                <p class="text-xs text-slate-500 mt-1">영단어와 한글 뜻 문제가 무작위로 섞여 나옵니다.</p>
              </div>
            </label>
          </div>
        </div>

        <!-- 추가 옵션 (순서 섞기 / 문제 수 제한) -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-1">
          <div class="flex items-center justify-between p-3.5 rounded-xl bg-slate-50 border border-slate-200">
            <div>
              <div class="text-sm font-bold text-slate-800">문제 순서 섞기</div>
              <div class="text-xs text-slate-500">단어를 무작위 순서로 출제합니다</div>
            </div>
            <input type="checkbox" id="shuffleToggle" checked class="w-5 h-5 accent-indigo-600 rounded cursor-pointer" />
          </div>

          <div class="flex items-center justify-between p-3.5 rounded-xl bg-slate-50 border border-slate-200">
            <div>
              <div class="text-sm font-bold text-slate-800">문항 수 제한</div>
              <div class="text-xs text-slate-500">한 번에 풀 문제 개수를 정합니다</div>
            </div>
            <select id="limitSelect" class="bg-white border border-slate-300 rounded-lg px-2.5 py-1.5 text-sm font-semibold text-slate-700 focus:outline-none focus:ring-2 focus:ring-indigo-500">
              <option value="all">전체 다 풀기</option>
              <option value="10">10문제</option>
              <option value="20">20문제</option>
              <option value="30">30문제</option>
              <option value="50">50문제</option>
            </select>
          </div>
        </div>

        <!-- 시작 버튼 영역 -->
        <div class="pt-2 flex flex-col sm:flex-row gap-3">
          <button type="button" onclick="startQuiz('normal')" class="flex-1 bg-indigo-600 hover:bg-indigo-700 active:scale-[0.99] text-white font-bold py-3.5 px-6 rounded-xl shadow-md shadow-indigo-200 transition-all text-base">
            테스트 시작하기
          </button>
          <button type="button" id="setupRetryWrongBtn" onclick="startQuiz('wrongOnly')" class="hidden bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 font-bold py-3.5 px-5 rounded-xl transition-all text-sm sm:text-base">
            저장된 오답만 풀기 (<span id="setupWrongCount">0</span>개)
          </button>
        </div>
      </div>

      <!-- 1-B. 진행 중인 테스트 화면 -->
      <div id="quizActivePanel" class="hidden space-y-4 animate-pop">
        <!-- 상단 진행 상태 바 -->
        <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-sm space-y-3">
          <div class="flex items-center justify-between text-xs sm:text-sm font-bold">
            <div class="flex items-center gap-2">
              <span id="quizModeBadge" class="px-2.5 py-1 rounded-lg bg-indigo-50 text-indigo-700">영단어 → 뜻</span>
            </div>
            <div class="flex items-center gap-3">
              <span id="streakBadge" class="hidden px-2.5 py-1 rounded-lg bg-amber-50 text-amber-700 border border-amber-200">🔥 0연속</span>
              <span class="text-slate-600"><span id="currentQNum" class="text-indigo-600 font-extrabold">1</span> / <span id="totalQNum">20</span></span>
            </div>
          </div>

          <!-- 프로그레스 바 -->
          <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
            <div id="quizProgressBar" class="h-full bg-indigo-600 rounded-full transition-all duration-300" style="width: 5%"></div>
          </div>

          <div class="flex items-center justify-between text-xs text-slate-500">
            <div>
              정답: <span id="liveCorrectCount" class="font-bold text-emerald-600">0</span>개 ·
              오답: <span id="liveWrongCount" class="font-bold text-rose-600">0</span>개
            </div>
            <button type="button" onclick="confirmQuitQuiz()" class="text-slate-400 hover:text-slate-700 font-semibold underline">
              테스트 종료
            </button>
          </div>
        </div>

        <!-- 문제 카드 -->
        <div id="questionCard" class="bg-white rounded-2xl border border-slate-200 shadow-sm p-6 sm:p-10 text-center space-y-6">
          <div class="space-y-2">
            <p id="promptInstruction" class="text-xs sm:text-sm font-semibold text-slate-400 uppercase tracking-wider">다음 영단어의 뜻을 입력하세요</p>
            <div class="flex items-center justify-center gap-3">
              <h3 id="promptText" class="text-3xl sm:text-4xl font-extrabold text-slate-900 break-keep leading-snug">
                dining room
              </h3>
              <!-- 영어 발음 듣기 버튼 (Web Speech API) -->
              <button type="button" id="speakBtn" onclick="speakCurrentWord()" title="발음 듣기" class="p-2.5 rounded-full bg-slate-100 hover:bg-indigo-50 text-slate-600 hover:text-indigo-600 transition-colors">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5zm4.54 3.46a5 5 0 010 7.07m2.83-9.9a9 9 0 010 12.73" />
                </svg>
              </button>
            </div>
            <!-- 힌트 표시 영역 -->
            <p id="hintDisplay" class="text-sm font-semibold text-amber-600 h-5"></p>
          </div>

          <!-- 입력 폼 -->
          <div class="max-w-md mx-auto space-y-3">
            <input
              type="text"
              id="answerInput"
              autocomplete="off"
              autocapitalize="off"
              spellcheck="false"
              placeholder="정답을 입력하고 Enter를 누르세요"
              class="w-full text-center text-lg sm:text-xl font-bold px-4 py-3.5 rounded-xl border-2 border-slate-300 focus:border-indigo-600 focus:outline-none transition-colors"
            />

            <!-- 제출 전 버튼들 -->
            <div id="preSubmitActions" class="flex gap-2">
              <button type="button" onclick="showHint()" class="px-4 py-3 rounded-xl bg-amber-50 hover:bg-amber-100 text-amber-700 font-bold text-sm border border-amber-200 transition-colors">
                💡 힌트
              </button>
              <button type="button" onclick="skipQuestion()" class="px-4 py-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-600 font-bold text-sm transition-colors">
                모르겠어요
              </button>
              <button type="button" onclick="submitAnswer()" class="flex-1 py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-base shadow-sm transition-colors">
                정답 확인 (Enter)
              </button>
            </div>
          </div>

          <!-- 채점 결과 피드백 영역 -->
          <div id="feedbackBox" class="hidden max-w-md mx-auto rounded-xl p-4 sm:p-5 text-left space-y-3 border">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2">
                <span id="feedbackIcon" class="text-xl">✅</span>
                <span id="feedbackTitle" class="font-extrabold text-base sm:text-lg">정답입니다!</span>
              </div>
            </div>

            <div class="bg-white/80 rounded-lg p-3 space-y-1 text-sm">
              <div class="flex justify-between gap-2">
                <span class="text-slate-500 font-medium">영단어:</span>
                <span id="feedbackEn" class="font-bold text-slate-900">dining room</span>
              </div>
              <div class="flex justify-between gap-2">
                <span class="text-slate-500 font-medium">정답 뜻:</span>
                <span id="feedbackKo" class="font-bold text-indigo-700 text-right">식당</span>
              </div>
              <div id="userTypedRow" class="flex justify-between gap-2 pt-1 border-t border-slate-200/70">
                <span class="text-slate-500 font-medium">내가 쓴 답:</span>
                <span id="feedbackUserTyped" class="font-semibold text-rose-600 text-right">-</span>
              </div>
            </div>

            <div class="flex flex-col sm:flex-row gap-2 pt-1">
              <!-- 오답일 경우 정답 인정 예외 버튼 -->
              <button type="button" id="overrideCorrectBtn" onclick="overrideAsCorrect()" class="hidden px-3 py-2.5 rounded-lg bg-white hover:bg-emerald-50 text-emerald-700 border border-emerald-300 font-bold text-xs transition-colors">
                ✓ 내 답도 정답으로 인정하기
              </button>
              <button type="button" id="nextQuestionBtn" onclick="nextQuestion()" class="flex-1 py-2.5 px-4 rounded-lg bg-slate-900 hover:bg-slate-800 text-white font-bold text-sm transition-colors">
                다음 문제 (Enter) →
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- 1-C. 테스트 결과 요약 화면 -->
      <div id="quizResultPanel" class="hidden bg-white rounded-2xl border border-slate-200 shadow-sm p-6 sm:p-8 space-y-6 animate-pop">
        <div class="text-center space-y-2">
          <div id="resultEmoji" class="text-5xl">🎉</div>
          <h2 class="text-2xl font-extrabold text-slate-900">테스트 완료!</h2>
          <p id="resultSubtitle" class="text-sm text-slate-500">수고하셨습니다. 학습 결과를 확인해보세요.</p>
        </div>

        <!-- 점수 카드 -->
        <div class="grid grid-cols-3 gap-3 max-w-lg mx-auto">
          <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 text-center">
            <div class="text-xs font-bold text-slate-500">정답률</div>
            <div id="resultAccuracy" class="text-2xl sm:text-3xl font-extrabold text-indigo-600 mt-1">100%</div>
          </div>
          <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-4 text-center">
            <div class="text-xs font-bold text-emerald-700">맞힌 문제</div>
            <div id="resultCorrect" class="text-2xl sm:text-3xl font-extrabold text-emerald-600 mt-1">0</div>
          </div>
          <div class="bg-rose-50 border border-rose-200 rounded-xl p-4 text-center">
            <div class="text-xs font-bold text-rose-700">틀린 문제</div>
            <div id="resultWrong" class="text-2xl sm:text-3xl font-extrabold text-rose-600 mt-1">0</div>
          </div>
        </div>

        <!-- 핵심 액션: 틀린 문제만 다시 풀기 -->
        <div class="max-w-lg mx-auto flex flex-col sm:flex-row gap-3">
          <button type="button" id="retrySessionWrongBtn" onclick="retrySessionWrongWords()" class="flex-1 bg-rose-600 hover:bg-rose-700 text-white font-bold py-3.5 px-5 rounded-xl shadow-md shadow-rose-200 transition-all flex items-center justify-center gap-2">
            <span>🔄 틀린 단어만 다시 풀기 (<span id="sessionWrongBtnCount">0</span>개)</span>
          </button>
          <button type="button" onclick="resetToSetup()" class="bg-slate-100 hover:bg-slate-200 text-slate-800 font-bold py-3.5 px-5 rounded-xl transition-all">
            설정으로 돌아가기
          </button>
        </div>

        <!-- 이번 회차 틀린 단어 목록 -->
        <div id="sessionWrongListContainer" class="space-y-3 pt-2 border-t border-slate-100">
          <h3 class="text-sm font-extrabold text-rose-600 flex items-center gap-1.5">
            <span>이번 테스트에서 틀린 단어</span>
          </h3>
          <div id="sessionWrongList" class="divide-y divide-slate-100 border border-slate-200 rounded-xl overflow-hidden">
            <!-- JS 렌더링 -->
          </div>
        </div>
      </div>

    </section>

    <!-- ========================================== -->
    <!-- 2. 오답노트 탭                             -->
    <!-- ========================================== -->
    <section id="viewWrong" class="hidden space-y-5 animate-pop">
      <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h2 class="text-xl font-extrabold text-slate-900">나의 오답노트</h2>
          <p class="text-sm text-slate-500 mt-0.5">테스트에서 틀린 단어들이 자동 저장됩니다. 맞히면 오답노트에서 자동으로 제외됩니다.</p>
        </div>
        <div class="flex flex-wrap gap-2">
          <button type="button" id="startWrongNoteQuizBtn" onclick="startQuiz('wrongOnly')" class="bg-rose-600 hover:bg-rose-700 disabled:bg-slate-300 text-white font-bold text-sm px-4 py-2.5 rounded-xl shadow-sm transition-colors">
            오답 전체 다시 풀기
          </button>
          <button type="button" id="clearAllWrongBtn" onclick="openResetConfirmModal()" class="bg-slate-100 hover:bg-rose-50 hover:text-rose-600 hover:border-rose-200 border border-slate-200 text-slate-700 font-bold text-sm px-3.5 py-2.5 rounded-xl transition-colors">
            오답노트 초기화 (리셋)
          </button>
        </div>
      </div>

      <div id="wrongNoteEmptyState" class="hidden bg-white rounded-2xl border border-slate-200 p-12 text-center space-y-2">
        <div class="text-4xl">✨</div>
        <h3 class="text-lg font-bold text-slate-800">오답노트가 비어 있습니다!</h3>
        <p class="text-sm text-slate-500">단어 테스트에서 틀린 문제가 생기면 이곳에 자동으로 모입니다.</p>
      </div>

      <div id="wrongNoteGrid" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
        <!-- JS로 오답 카드 렌더링 -->
      </div>
    </section>

    <!-- ========================================== -->
    <!-- 3. 전체 단어장 탭                           -->
    <!-- ========================================== -->
    <section id="viewList" class="hidden space-y-4 animate-pop">
      <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-sm space-y-4">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <h2 class="text-xl font-extrabold text-slate-900">전체 단어장</h2>
            <p class="text-xs sm:text-sm text-slate-500">총 <span id="filteredListCount" class="font-bold text-indigo-600">0</span>개의 단어</p>
          </div>
          <!-- 암기용 가리기 버튼 -->
          <div class="flex gap-2">
            <button type="button" id="toggleHideEnBtn" onclick="toggleMask('en')" class="px-3 py-2 rounded-xl text-xs font-bold border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-700 transition-colors">
              영단어 가리기
            </button>
            <button type="button" id="toggleHideKoBtn" onclick="toggleMask('ko')" class="px-3 py-2 rounded-xl text-xs font-bold border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-700 transition-colors">
              한글 뜻 가리기
            </button>
          </div>
        </div>

        <!-- 검색 입력창 -->
        <div>
          <input
            type="text"
            id="wordSearchInput"
            oninput="renderWordList()"
            placeholder="영단어 또는 한글 뜻 검색..."
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:border-indigo-500"
          />
        </div>
      </div>

      <!-- 단어 리스트 테이블 -->
      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="divide-y divide-slate-100" id="wordListContainer">
          <!-- JS로 렌더링 -->
        </div>
      </div>
    </section>

  </main>

  <!-- 오답노트 초기화 확인 모달 (confirm() 대체) -->
  <div id="resetConfirmModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl border border-slate-200 shadow-xl max-w-sm w-full p-6 space-y-4 animate-pop">
      <div class="space-y-1.5">
        <h3 class="text-lg font-extrabold text-slate-900">오답노트를 초기화할까요?</h3>
        <p class="text-sm text-slate-500">저장된 모든 오답 기록이 삭제되며 복구할 수 없습니다.</p>
      </div>
      <div class="flex gap-2.5 pt-2">
        <button type="button" onclick="closeResetConfirmModal()" class="flex-1 py-2.5 px-4 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm transition-colors">
          취소
        </button>
        <button type="button" onclick="confirmResetWrongWords()" class="flex-1 py-2.5 px-4 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-sm transition-colors">
          초기화하기
        </button>
      </div>
    </div>
  </div>

  <!-- 토스트 알림 (alert 대체) -->
  <div id="toastMessage" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-900 text-white text-sm font-semibold px-4 py-2.5 rounded-xl shadow-lg transition-opacity">
    알림 메시지
  </div>

  <script>
    // =========================================================================
    // 1. 통합 전체 단어 데이터 (총 256단어, 페이지 구분 없음)
    // =========================================================================
    const RAW_VOCAB_DATA = [
      { id: 1, en: "dining room", ko: "식당" },
      { id: 2, en: "while", ko: "~하는 동안" },
      { id: 3, en: "living room", ko: "거실" },
      { id: 4, en: "sewing machine", ko: "재봉틀" },
      { id: 5, en: "needles", ko: "바늘들" },
      { id: 6, en: "after", ko: "~뒤에, 후에" },
      { id: 7, en: "surprise", ko: "놀람, 놀라게 하다" },
      { id: 8, en: "drawer", ko: "서랍" },
      { id: 9, en: "remember", ko: "기억하다" },
      { id: 10, en: "return", ko: "돌아오다" },
      { id: 11, en: "next to", ko: "옆에" },
      { id: 12, en: "always", ko: "항상" },
      { id: 13, en: "special", ko: "특별한" },
      { id: 14, en: "present", ko: "선물" },
      { id: 15, en: "leave", ko: "떠나다" },
      { id: 16, en: "will", ko: "~할 것이다. (미래)" },
      { id: 17, en: "when", ko: "~할 때" },
      { id: 18, en: "gone", ko: "가버린" },
      { id: 19, en: "each other", ko: "(둘이서) 서로" },
      { id: 20, en: "lost", ko: "lose의 과거" },
      { id: 21, en: "pirate", ko: "해적" },
      { id: 22, en: "captain", ko: "선장" },
      { id: 23, en: "space", ko: "우주" },
      { id: 24, en: "planet", ko: "행성" },
      { id: 25, en: "numbers", ko: "숫자들" },
      { id: 26, en: "learn", ko: "배우다" },
      { id: 27, en: "art", ko: "미술" },
      { id: 28, en: "math", ko: "수학" },
      { id: 29, en: "science", ko: "과학" },
      { id: 30, en: "reading", ko: "독서" },
      { id: 31, en: "favorite", ko: "매우 좋아하는" },
      { id: 32, en: "imagine", ko: "상상하다" },
      { id: 33, en: "subject", ko: "과목" },
      { id: 34, en: "different", ko: "다른" },
      { id: 35, en: "use", ko: "사용하다" },
      { id: 36, en: "decide", ko: "결정하다" },
      { id: 37, en: "talk", ko: "말하다" },
      { id: 38, en: "funny", ko: "웃긴" },
      { id: 39, en: "Mars", ko: "화성" },
      { id: 40, en: "clean", ko: "깨끗한" },
      { id: 41, en: "custodian", ko: "관리인" },
      { id: 42, en: "week", ko: "주" },
      { id: 43, en: "sick", ko: "아픈" },
      { id: 44, en: "glad", ko: "기쁜" },
      { id: 45, en: "miss", ko: "그리워하다" },
      { id: 46, en: "keep", ko: "(어떤 상태로) 두다, 유지하다" },
      { id: 47, en: "last", ko: "지난" },
      { id: 48, en: "hope", ko: "기대하다, 바라다" },
      { id: 49, en: "care for", ko: "돌보다" },
      { id: 50, en: "soon", ko: "곧" },
      { id: 51, en: "hard", ko: "열심히" },
      { id: 52, en: "say-said", ko: "말하다 - 과거형" },
      { id: 53, en: "feel", ko: "느끼다" },
      { id: 54, en: "better", ko: "더 나은" },
      { id: 55, en: "because", ko: "왜냐하면" },
      { id: 56, en: "well", ko: "좋은, 잘" },
      { id: 57, en: "again", ko: "다시" },
      { id: 58, en: "dark", ko: "어두운" },
      { id: 59, en: "bright", ko: "밝은" },
      { id: 60, en: "beautiful", ko: "아름다운" },
      { id: 61, en: "picture", ko: "그림" },
      { id: 62, en: "wall", ko: "벽" },
      { id: 63, en: "visitors", ko: "방문객들, 손님들" },
      { id: 64, en: "never", ko: "결코 ~않다" },
      { id: 65, en: "rest", ko: "휴식하다" },
      { id: 66, en: "hurt", ko: "아프게하다" },
      { id: 67, en: "pass", ko: "지나가다" },
      { id: 68, en: "anymore", ko: "더 이상, 이제는" },
      { id: 69, en: "light", ko: "빛" },
      { id: 70, en: "stay", ko: "머물다" },
      { id: 71, en: "paint", ko: "그림을 그리다" },
      { id: 72, en: "would like", ko: "~를 원하다" },
      { id: 73, en: "reply", ko: "대답하다" },
      { id: 74, en: "show", ko: "보여주다" },
      { id: 75, en: "visit", ko: "방문하다" },
      { id: 76, en: "rules", ko: "규칙" },
      { id: 77, en: "trouble", ko: "문제" },
      { id: 78, en: "dig", ko: "땅을 파다" },
      { id: 79, en: "chase", ko: "쫓다" },
      { id: 80, en: "chew", ko: "씹다" },
      { id: 81, en: "need", ko: "필요하다" },
      { id: 82, en: "run out", ko: "밖으로 뛰어 나가다" },
      { id: 83, en: "sometimes", ko: "때때로" },
      { id: 84, en: "neighbor", ko: "이웃" },
      { id: 85, en: "yell", ko: "소리치다" },
      { id: 86, en: "get into trouble", ko: "말썽을 일으키다" },
      { id: 87, en: "plant", ko: "식물" },
      { id: 88, en: "get out", ko: "나가다" },
      { id: 89, en: "puppy", ko: "강아지" },
      { id: 90, en: "garden", ko: "정원" },
      { id: 91, en: "empty lot", ko: "공터" },
      { id: 92, en: "idea", ko: "생각" },
      { id: 93, en: "gray", ko: "회색" },
      { id: 94, en: "point", ko: "가리키다" },
      { id: 95, en: "wait", ko: "기다리다" },
      { id: 96, en: "apartment building", ko: "아파트 건물" },
      { id: 97, en: "street", ko: "거리" },
      { id: 98, en: "can-could", ko: "할수 있다 - 과거형" },
      { id: 99, en: "come-came", ko: "오다 - 과거형" },
      { id: 100, en: "dig-dug", ko: "땅을 파다 - 과거형" },
      { id: 101, en: "weed", ko: "잡초" },
      { id: 102, en: "go-went", ko: "가다 - 과거형" },
      { id: 103, en: "store", ko: "가게, 상점" },
      { id: 104, en: "buy-bought", ko: "사다 - 과거형" },
      { id: 105, en: "climb", ko: "기어오르다" },
      { id: 106, en: "rushing", ko: "세차게 흐르는" },
      { id: 107, en: "slip", ko: "미끄러지다" },
      { id: 108, en: "branch", ko: "나뭇가지" },
      { id: 109, en: "police officer", ko: "경찰관" },
      { id: 110, en: "rail", ko: "난간" },
      { id: 111, en: "safe", ko: "안전한" },
      { id: 112, en: "grab", ko: "잡다" },
      { id: 113, en: "suddenly", ko: "갑자기" },
      { id: 114, en: "pull", ko: "당기다" },
      { id: 115, en: "fell into", ko: "~에 빠지다(과거형)" },
      { id: 116, en: "held on", ko: "잡다(과거형)" },
      { id: 117, en: "should", ko: "~해야만 한다" },
      { id: 118, en: "slid", ko: "미끄러지다(과거형)" },
      { id: 119, en: "carry", ko: "나르다, 가지고 가다" },
      { id: 120, en: "saw", ko: "보다(과거형)" },
      { id: 121, en: "flew", ko: "날다(과거형)" },
      { id: 122, en: "came", ko: "오다(과거형)" },
      { id: 123, en: "rope", ko: "밧줄" },
      { id: 124, en: "save", ko: "구하다" },
      { id: 125, en: "fur", ko: "털" },
      { id: 126, en: "oil", ko: "석유" },
      { id: 127, en: "oil tanker", ko: "석유 수송선" },
      { id: 128, en: "Alaska", ko: "알래스카" },
      { id: 129, en: "rescue team", ko: "구조대" },
      { id: 130, en: "pen", ko: "우리, 축사" },
      { id: 131, en: "skin", ko: "피부" },
      { id: 132, en: "across", ko: "~을 가로질러" },
      { id: 133, en: "sea otter", ko: "해달" },
      { id: 134, en: "stick", ko: "달라붙다" },
      { id: 135, en: "shore", ko: "해안" },
      { id: 136, en: "reef", ko: "암초" },
      { id: 137, en: "protect", ko: "보호하다" },
      { id: 138, en: "spill", ko: "엎지르다" },
      { id: 139, en: "dry", ko: "마른, 물기없는" },
      { id: 140, en: "may", ko: "~일지도 모른다" },
      { id: 141, en: "million", ko: "백만" },
      { id: 142, en: "must", ko: "~해야만 한다" },
      { id: 143, en: "take care of", ko: "돌보다" },
      { id: 144, en: "gather", ko: "모으다" },
      { id: 145, en: "leaves", ko: "나뭇잎들" },
      { id: 146, en: "sailboat", ko: "돛단배" },
      { id: 147, en: "sail", ko: "항해하다, 배를 타고가다" },
      { id: 148, en: "side", ko: "옆, 측면" },
      { id: 149, en: "canyon", ko: "협곡" },
      { id: 150, en: "deep", ko: "깊은" },
      { id: 151, en: "finally", ko: "마침내" },
      { id: 152, en: "trip", ko: "(발이) 걸리다" },
      { id: 153, en: "put on", ko: "입다, 신다" },
      { id: 154, en: "get on", ko: "올라 타다" },
      { id: 155, en: "road", ko: "길, 도로" },
      { id: 156, en: "reach", ko: "도달하다, 도착하다" },
      { id: 157, en: "ground", ko: "땅" },
      { id: 158, en: "muddy", ko: "진흙투성이의, 질퍽한" },
      { id: 159, en: "through", ko: "~을 통하여" },
      { id: 160, en: "vacation", ko: "휴가, 방학" },
      { id: 161, en: "airport", ko: "공항" },
      { id: 162, en: "luggage", ko: "짐가방" },
      { id: 163, en: "seat", ko: "자리, 좌석" },
      { id: 164, en: "suitcase", ko: "여행용 가방" },
      { id: 165, en: "another", ko: "또다른" },
      { id: 166, en: "leave - left", ko: "놔두다, 떠나다 - (과거)" },
      { id: 167, en: "alone", ko: "혼자" },
      { id: 168, en: "same", ko: "같은" },
      { id: 169, en: "travel", ko: "여행하다" },
      { id: 170, en: "place", ko: "장소" },
      { id: 171, en: "land", ko: "착륙하다" },
      { id: 172, en: "hug", ko: "포옹, 안아주다" },
      { id: 173, en: "right", ko: "옳은" },
      { id: 174, en: "around", ko: "주위의" },
      { id: 175, en: "past", ko: "과거" },
      { id: 176, en: "wagon", ko: "마차" },
      { id: 177, en: "desert", ko: "사막" },
      { id: 178, en: "camel", ko: "낙타" },
      { id: 179, en: "without", ko: "~없이는" },
      { id: 180, en: "back", ko: "등" },
      { id: 181, en: "water buffalo", ko: "물소" },
      { id: 182, en: "heavy", ko: "무거운" },
      { id: 183, en: "plow", ko: "밭을 갈다" },
      { id: 184, en: "field", ko: "들판, 논밭" },
      { id: 185, en: "mountain", ko: "산" },
      { id: 186, en: "easily", ko: "쉽게" },
      { id: 187, en: "long ago", ko: "오래전에" },
      { id: 188, en: "still", ko: "여전히" },
      { id: 189, en: "these days", ko: "요즘" },
      { id: 190, en: "price", ko: "가격" },
      { id: 191, en: "a lot of", ko: "많은" },
      { id: 192, en: "spend", ko: "(돈, 시간을) 사용하다" },
      { id: 193, en: "each", ko: "각각의" },
      { id: 194, en: "month", ko: "달" },
      { id: 195, en: "close", ko: "가까이" },
      { id: 196, en: "far", ko: "멀리 떨어진" },
      { id: 197, en: "carpool", ko: "카풀하다" },
      { id: 198, en: "job", ko: "일, 직업" },
      { id: 199, en: "exercise", ko: "운동하다" },
      { id: 200, en: "grocery store", ko: "식료품점" },
      { id: 201, en: "monthly", ko: "매달의" },
      { id: 202, en: "take a nap", ko: "낮잠자다" },
      { id: 203, en: "everywhere", ko: "모든 장소, 모든 곳" },
      { id: 204, en: "maybe", ko: "아마도" },
      { id: 205, en: "pay", ko: "돈을 지불하다" },
      { id: 206, en: "quickly", ko: "빠르게" },
      { id: 207, en: "mow", ko: "잔디를 깎다" },
      { id: 208, en: "lawn", ko: "잔디" },
      { id: 209, en: "lawnmower", ko: "잔디 깎는 기계" },
      { id: 210, en: "proud", ko: "자랑스러운" },
      { id: 211, en: "keep ~ing", ko: "계속 ~하다" },
      { id: 212, en: "enough", ko: "충분한" },
      { id: 213, en: "walk", ko: "산책시키다" },
      { id: 214, en: "try", ko: "노력하다, 시도하다" },
      { id: 215, en: "really", ko: "정말로" },
      { id: 216, en: "firefighter", ko: "소방관" },
      { id: 217, en: "put out", ko: "(불을) 끄다" },
      { id: 218, en: "important", ko: "중요한" },
      { id: 219, en: "task", ko: "일, 업무" },
      { id: 220, en: "flood", ko: "홍수" },
      { id: 221, en: "earthquake", ko: "지진" },
      { id: 222, en: "accident", ko: "사고" },
      { id: 223, en: "scientist", ko: "과학자" },
      { id: 224, en: "study", ko: "연구하다" },
      { id: 225, en: "fresh", ko: "신선한" },
      { id: 226, en: "air", ko: "공기" },
      { id: 227, en: "country", ko: "나라" },
      { id: 228, en: "architect", ko: "건축가" },
      { id: 229, en: "owner", ko: "주인" },
      { id: 230, en: "interesting", ko: "흥미로운" },
      { id: 231, en: "happen", ko: "발생하다, 생기다" },
      { id: 232, en: "shovel", ko: "삽" },
      { id: 233, en: "dirt", ko: "흙" },
      { id: 234, en: "go out", ko: "(불이) 꺼지다" },
      { id: 235, en: "felt", ko: "느끼다 (과거형)" },
      { id: 236, en: "ago", ko: "전에" },
      { id: 237, en: "stuck", ko: "끼인" },
      { id: 238, en: "between", ko: "사이에" },
      { id: 239, en: "lift", ko: "들어올리다" },
      { id: 240, en: "park ranger", ko: "공원 순찰대원" },
      { id: 241, en: "look after", ko: "돌보다" },
      { id: 242, en: "usually", ko: "대개는, 보통" },
      { id: 243, en: "careful", ko: "조심스러운" },
      { id: 244, en: "wild", ko: "야생의" },
      { id: 245, en: "back away", ko: "뒤로 물러서다" },
      { id: 246, en: "above", ko: "위쪽의" },
      { id: 247, en: "dangerous", ko: "위험한" },
      { id: 248, en: "how about", ko: "~는 어때?" },
      { id: 249, en: "once", ko: "한번은" },
      { id: 250, en: "experience", ko: "경험" },
      { id: 251, en: "scary", ko: "무서운" },
      { id: 252, en: "platform", ko: "발판" },
      { id: 253, en: "blow", ko: "(바람이) 불다" },
      { id: 254, en: "take", ko: "(시간이) 걸리다" },
      { id: 255, en: "view", ko: "경치, 풍경" },
      { id: 256, en: "top", ko: "꼭대기" }
    ];

    // =========================================================================
    // 2. 앱 전역 상태 관리
    // =========================================================================
    const STORAGE_KEY = "yoons_vocab_26_11_wrong_ids";
    let wrongWordIds = new Set(); // 영구 저장 오답 ID 목록

    // 현재 퀴즈 세션 상태
    let quizQueue = [];
    let currentIndex = 0;
    let currentDirection = "en2ko"; // 'en2ko' 또는 'ko2en'
    let isAnswered = false;
    let lastAnswerWasCorrect = false;
    let correctCount = 0;
    let streakCount = 0;
    let sessionWrongItems = []; // 이번 세션에서 틀린 항목들 ({ word, direction, userTyped })
    let maskState = { en: false, ko: false };

    // =========================================================================
    // 3. 초기화 및 로컬 스토리지 연동
    // =========================================================================
    window.addEventListener("DOMContentLoaded", () => {
      loadWrongIdsFromStorage();
      updateWrongBadges();
      renderWordList();

      // Enter 키 입력 처리 (제출 <-> 다음 문제)
      const answerInput = document.getElementById("answerInput");
      answerInput.addEventListener("keydown", (e) => {
        if (e.key === "Enter") {
          e.preventDefault();
          if (!isAnswered) {
            submitAnswer();
          } else {
            nextQuestion();
          }
        }
      });
    });

    function loadWrongIdsFromStorage() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          const parsed = JSON.parse(saved);
          if (Array.isArray(parsed)) {
            wrongWordIds = new Set(parsed);
          }
        }
      } catch (err) {
        console.error("오답 목록 불러오기 오류:", err);
      }
    }

    function saveWrongIdsToStorage() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify([...wrongWordIds]));
      } catch (err) {
        console.error("오답 목록 저장 오류:", err);
      }
      updateWrongBadges();
    }

    function updateWrongBadges() {
      const count = wrongWordIds.size;
      document.getElementById("tabWrongCount").textContent = count;
      document.getElementById("headerWrongBadgeMobile").textContent = `오답 ${count}개`;

      const setupRetryBtn = document.getElementById("setupRetryWrongBtn");
      const setupWrongCount = document.getElementById("setupWrongCount");
      if (count > 0) {
        setupRetryBtn.classList.remove("hidden");
        setupWrongCount.textContent = count;
      } else {
        setupRetryBtn.classList.add("hidden");
      }
    }

    function showToast(msg) {
      const toast = document.getElementById("toastMessage");
      toast.textContent = msg;
      toast.classList.remove("hidden");
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => {
        toast.classList.add("hidden");
      }, 2200);
    }

    // =========================================================================
    // 4. 탭 전환 로직
    // =========================================================================
    function switchTab(tabName) {
      const views = {
        quiz: document.getElementById("viewQuiz"),
        wrong: document.getElementById("viewWrong"),
        list: document.getElementById("viewList")
      };
      const btns = {
        quiz: document.getElementById("tabBtnQuiz"),
        wrong: document.getElementById("tabBtnWrong"),
        list: document.getElementById("tabBtnList")
      };

      Object.keys(views).forEach((key) => {
        if (key === tabName) {
          views[key].classList.remove("hidden");
          btns[key].classList.add("bg-white", "text-indigo-600", "shadow-sm");
          btns[key].classList.remove("text-slate-600");
        } else {
          views[key].classList.add("hidden");
          btns[key].classList.remove("bg-white", "text-indigo-600", "shadow-sm");
          btns[key].classList.add("text-slate-600");
        }
      });

      if (tabName === "wrong") {
        renderWrongNote();
      } else if (tabName === "list") {
        renderWordList();
      }
    }

    // =========================================================================
    // 5. 스마트 채점 알고리즘 (영단어 & 한글 뜻 유연 비교)
    // =========================================================================
    function normalizeEnglish(str) {
      return str
        .toLowerCase()
        .replace(/~/g, "")
        .replace(/\s*-\s*/g, "-") // "leave - left" -> "leave-left"
        .replace(/\s+/g, " ")
        .trim();
    }

    function checkEnglishAnswer(userInput, targetEn) {
      const u = normalizeEnglish(userInput);
      const t = normalizeEnglish(targetEn);
      if (!u) return false;
      if (u === t) return true;

      // 하이픈/물결 제거 버전도 허용 (예: "say-said" 입력 시 "say said"도 허용)
      const uLoose = u.replace(/[-~]/g, " ").replace(/\s+/g, " ").trim();
      const tLoose = t.replace(/[-~]/g, " ").replace(/\s+/g, " ").trim();
      if (uLoose === tLoose) return true;

      return false;
    }

    function cleanKoreanToken(str) {
      return str
        .replace(/\([^)]*\)/g, "") // 괄호 안 부연설명 제거: (미래), (과거형), (둘이서) 등
        .replace(/[~.,?!'"-]/g, " ") // 물결, 하이픈, 문장부호 제거
        .replace(/\s+/g, "") // 띄어쓰기 무시 비교용
        .trim();
    }

    function checkKoreanAnswer(userInput, targetKo) {
      const rawUser = userInput.trim();
      if (!rawUser) return false;

      // 1) 전체 문장 정제 후 일치 여부 확인
      const cleanedUser = cleanKoreanToken(rawUser);
      const cleanedFullTarget = cleanKoreanToken(targetKo);
      if (cleanedUser && cleanedUser === cleanedFullTarget) return true;

      // 2) 쉼표(,)로 구분된 복수 뜻 중 하나만 정확히 입력해도 정답 처리
      const parts = targetKo.split(",").map((p) => cleanKoreanToken(p)).filter(Boolean);
      for (const part of parts) {
        if (cleanedUser === part) return true;
      }

      // 3) 하이픈(-) 앞의 핵심 뜻만 입력한 경우 허용 (예: "말하다 - 과거형" -> "말하다")
      if (targetKo.includes("-")) {
        const beforeHyphen = cleanKoreanToken(targetKo.split("-")[0]);
        if (beforeHyphen && cleanedUser === beforeHyphen) return true;
      }

      return false;
    }

    // =========================================================================
    // 6. 퀴즈 시작, 진행, 채점, 다음 문제 흐름
    // =========================================================================
    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function startQuiz(sourceType, customWordList = null) {
      let pool = [];

      if (sourceType === "custom" && customWordList) {
        pool = [...customWordList];
      } else if (sourceType === "wrongOnly") {
        pool = RAW_VOCAB_DATA.filter((w) => wrongWordIds.has(w.id));
        if (pool.length === 0) {
          showToast("저장된 오답이 없습니다!");
          return;
        }
      } else {
        pool = [...RAW_VOCAB_DATA];
      }

      // 순서 섞기 적용
      const shouldShuffle = document.getElementById("shuffleToggle").checked;
      if (shouldShuffle) {
        pool = shuffleArray(pool);
      }

      // 문항 수 제한 (오답 풀이나 커스텀 재도전일 때는 전체 출제)
      if (sourceType === "normal") {
        const limitVal = document.getElementById("limitSelect").value;
        if (limitVal !== "all") {
          pool = pool.slice(0, parseInt(limitVal, 10));
        }
      }

      quizQueue = pool;
      currentIndex = 0;
      correctCount = 0;
      streakCount = 0;
      sessionWrongItems = [];

      // UI 전환
      switchTab("quiz");
      document.getElementById("quizSetupPanel").classList.add("hidden");
      document.getElementById("quizResultPanel").classList.add("hidden");
      document.getElementById("quizActivePanel").classList.remove("hidden");

      renderCurrentQuestion();
    }

    function renderCurrentQuestion() {
      const wordObj = quizQueue[currentIndex];
      const selectedMode = document.querySelector('input[name="studyMode"]:checked').value;

      if (selectedMode === "mixed") {
        currentDirection = Math.random() < 0.5 ? "en2ko" : "ko2en";
      } else {
        currentDirection = selectedMode;
      }

      isAnswered = false;
      lastAnswerWasCorrect = false;

      // 상단 상태 업데이트
      document.getElementById("currentQNum").textContent = currentIndex + 1;
      document.getElementById("totalQNum").textContent = quizQueue.length;
      document.getElementById("liveCorrectCount").textContent = correctCount;
      document.getElementById("liveWrongCount").textContent = sessionWrongItems.length;

      const progressPct = ((currentIndex) / quizQueue.length) * 100;
      document.getElementById("quizProgressBar").style.width = `${Math.max(4, progressPct)}%`;

      const streakBadge = document.getElementById("streakBadge");
      if (streakCount >= 2) {
        streakBadge.textContent = `🔥 ${streakCount}연속 정답`;
        streakBadge.classList.remove("hidden");
      } else {
        streakBadge.classList.add("hidden");
      }

      // 문제 표시
      const promptInstruction = document.getElementById("promptInstruction");
      const promptText = document.getElementById("promptText");
      const speakBtn = document.getElementById("speakBtn");
      const answerInput = document.getElementById("answerInput");

      if (currentDirection === "en2ko") {
        document.getElementById("quizModeBadge").textContent = "영단어 → 뜻 쓰기";
        promptInstruction.textContent = "다음 영단어의 한글 뜻을 입력하세요";
        promptText.textContent = wordObj.en;
        speakBtn.classList.remove("hidden");
        answerInput.placeholder = "한글 뜻을 입력하세요...";
      } else {
        document.getElementById("quizModeBadge").textContent = "뜻 → 영단어 쓰기";
        promptInstruction.textContent = "다음 뜻에 해당하는 영단어를 입력하세요";
        promptText.textContent = wordObj.ko;
        speakBtn.classList.add("hidden");
        answerInput.placeholder = "영어 스펠링을 입력하세요...";
      }

      // 초기화
      document.getElementById("hintDisplay").textContent = "";
      answerInput.value = "";
      answerInput.disabled = false;
      answerInput.className = "w-full text-center text-lg sm:text-xl font-bold px-4 py-3.5 rounded-xl border-2 border-slate-300 focus:border-indigo-600 focus:outline-none transition-colors";

      document.getElementById("preSubmitActions").classList.remove("hidden");
      document.getElementById("feedbackBox").classList.add("hidden");
      document.getElementById("overrideCorrectBtn").classList.add("hidden");

      setTimeout(() => answerInput.focus(), 30);
    }

    function showHint() {
      const wordObj = quizQueue[currentIndex];
      const hintEl = document.getElementById("hintDisplay");

      if (currentDirection === "ko2en") {
        const masked = wordObj.en
          .split(" ")
          .map((part) => (part.length <= 1 ? part : part[0] + " _".repeat(part.length - 1)))
          .join("   ");
        hintEl.textContent = `힌트: ${masked} (${wordObj.en.length}글자)`;
      } else {
        const cleanKo = wordObj.ko.replace(/\([^)]*\)/g, "").trim();
        hintEl.textContent = `힌트: 첫 글자 '${cleanKo[0]}' (총 ${cleanKo.length}자)`;
      }
      document.getElementById("answerInput").focus();
    }

    function skipQuestion() {
      if (isAnswered) return;
      document.getElementById("answerInput").value = "";
      evaluateAnswer("(모름 / 건너뜀)", true);
    }

    function submitAnswer() {
      if (isAnswered) return;
      const inputVal = document.getElementById("answerInput").value.trim();
      if (!inputVal) {
        const inputEl = document.getElementById("answerInput");
        inputEl.classList.add("animate-shake");
        setTimeout(() => inputEl.classList.remove("animate-shake"), 350);
        inputEl.focus();
        return;
      }
      evaluateAnswer(inputVal, false);
    }

    function evaluateAnswer(userInput, isSkipped) {
      isAnswered = true;
      const wordObj = quizQueue[currentIndex];

      let isCorrect = false;
      if (!isSkipped) {
        if (currentDirection === "en2ko") {
          isCorrect = checkKoreanAnswer(userInput, wordObj.ko);
        } else {
          isCorrect = checkEnglishAnswer(userInput, wordObj.en);
        }
      }

      lastAnswerWasCorrect = isCorrect;
      const answerInput = document.getElementById("answerInput");
      answerInput.disabled = true;
      document.getElementById("preSubmitActions").classList.add("hidden");

      const feedbackBox = document.getElementById("feedbackBox");
      const feedbackIcon = document.getElementById("feedbackIcon");
      const feedbackTitle = document.getElementById("feedbackTitle");
      const userTypedRow = document.getElementById("userTypedRow");
      const overrideBtn = document.getElementById("overrideCorrectBtn");

      document.getElementById("feedbackEn").textContent = wordObj.en;
      document.getElementById("feedbackKo").textContent = wordObj.ko;

      if (isCorrect) {
        correctCount++;
        streakCount++;

        if (wrongWordIds.has(wordObj.id)) {
          wrongWordIds.delete(wordObj.id);
          saveWrongIdsToStorage();
        }

        answerInput.classList.add("border-emerald-500", "bg-emerald-50/40", "text-emerald-800");
        feedbackBox.className = "max-w-md mx-auto rounded-xl p-4 sm:p-5 text-left space-y-3 border border-emerald-200 bg-emerald-50 animate-pop";
        feedbackIcon.textContent = "✅";
        feedbackTitle.textContent = "정답입니다!";
        feedbackTitle.className = "font-extrabold text-base sm:text-lg text-emerald-800";
        userTypedRow.classList.add("hidden");
        overrideBtn.classList.add("hidden");
      } else {
        streakCount = 0;
        sessionWrongItems.push({
          word: wordObj,
          direction: currentDirection,
          userTyped: userInput
        });

        wrongWordIds.add(wordObj.id);
        saveWrongIdsToStorage();

        answerInput.classList.add("border-rose-500", "bg-rose-50/40", "text-rose-800");
        feedbackBox.className = "max-w-md mx-auto rounded-xl p-4 sm:p-5 text-left space-y-3 border border-rose-200 bg-rose-50 animate-pop";
        feedbackIcon.textContent = "❌";
        feedbackTitle.textContent = isSkipped ? "건너뛴 문제입니다" : "아쉬워요! 오답입니다";
        feedbackTitle.className = "font-extrabold text-base sm:text-lg text-rose-800";

        userTypedRow.classList.remove("hidden");
        document.getElementById("feedbackUserTyped").textContent = userInput;

        if (!isSkipped) {
          overrideBtn.classList.remove("hidden");
        } else {
          overrideBtn.classList.add("hidden");
        }
      }

      document.getElementById("liveCorrectCount").textContent = correctCount;
      document.getElementById("liveWrongCount").textContent = sessionWrongItems.length;
      feedbackBox.classList.remove("hidden");
    }

    function overrideAsCorrect() {
      if (!isAnswered || lastAnswerWasCorrect) return;
      const wordObj = quizQueue[currentIndex];

      lastAnswerWasCorrect = true;
      correctCount++;
      streakCount++;

      sessionWrongItems = sessionWrongItems.filter((item) => item.word.id !== wordObj.id);
      wrongWordIds.delete(wordObj.id);
      saveWrongIdsToStorage();

      const answerInput = document.getElementById("answerInput");
      answerInput.classList.remove("border-rose-500", "bg-rose-50/40", "text-rose-800");
      answerInput.classList.add("border-emerald-500", "bg-emerald-50/40", "text-emerald-800");

      const feedbackBox = document.getElementById("feedbackBox");
      feedbackBox.className = "max-w-md mx-auto rounded-xl p-4 sm:p-5 text-left space-y-3 border border-emerald-200 bg-emerald-50";
      document.getElementById("feedbackIcon").textContent = "✅";
      const feedbackTitle = document.getElementById("feedbackTitle");
      feedbackTitle.textContent = "정답으로 인정되었습니다!";
      feedbackTitle.className = "font-extrabold text-base sm:text-lg text-emerald-800";

      document.getElementById("overrideCorrectBtn").classList.add("hidden");
      document.getElementById("liveCorrectCount").textContent = correctCount;
      document.getElementById("liveWrongCount").textContent = sessionWrongItems.length;
      showToast("정답으로 처리되었습니다.");
    }

    function nextQuestion() {
      currentIndex++;
      if (currentIndex < quizQueue.length) {
        renderCurrentQuestion();
      } else {
        finishQuiz();
      }
    }

    function confirmQuitQuiz() {
      if (currentIndex === 0 && !isAnswered) {
        resetToSetup();
        return;
      }
      finishQuiz();
    }

    function finishQuiz() {
      document.getElementById("quizActivePanel").classList.add("hidden");
      document.getElementById("quizResultPanel").classList.remove("hidden");

      const answeredTotal = correctCount + sessionWrongItems.length;
      const accuracy = answeredTotal > 0 ? Math.round((correctCount / answeredTotal) * 100) : 0;

      document.getElementById("resultAccuracy").textContent = `${accuracy}%`;
      document.getElementById("resultCorrect").textContent = `${correctCount}개`;
      document.getElementById("resultWrong").textContent = `${sessionWrongItems.length}개`;

      const retryBtn = document.getElementById("retrySessionWrongBtn");
      const wrongListContainer = document.getElementById("sessionWrongListContainer");
      const wrongListEl = document.getElementById("sessionWrongList");

      if (sessionWrongItems.length > 0) {
        document.getElementById("resultEmoji").textContent = accuracy >= 80 ? "👏" : "💪";
        document.getElementById("resultSubtitle").textContent = "틀린 단어들만 모아서 바로 다시 도전해보세요!";
        retryBtn.classList.remove("hidden");
        document.getElementById("sessionWrongBtnCount").textContent = sessionWrongItems.length;
        wrongListContainer.classList.remove("hidden");

        wrongListEl.innerHTML = sessionWrongItems
          .map(
            (item) => `
            <div class="p-3.5 bg-white flex flex-col sm:flex-row sm:items-center justify-between gap-2">
              <div>
                <div class="font-extrabold text-slate-900">${item.word.en}</div>
                <div class="text-sm text-indigo-700 font-semibold mt-0.5">${item.word.ko}</div>
              </div>
              <div class="text-xs text-rose-600 bg-rose-50 px-2.5 py-1 rounded-lg self-start sm:self-center">
                입력한 답: <span class="font-bold">${escapeHtml(item.userTyped)}</span>
              </div>
            </div>
          `
          )
          .join("");
      } else {
        document.getElementById("resultEmoji").textContent = "🏆";
        document.getElementById("resultSubtitle").textContent = "완벽합니다! 모든 문제를 다 맞혔어요!";
        retryBtn.classList.add("hidden");
        wrongListContainer.classList.add("hidden");
      }
    }

    function retrySessionWrongWords() {
      if (sessionWrongItems.length === 0) return;
      const wordsToRetry = sessionWrongItems.map((item) => item.word);
      startQuiz("custom", wordsToRetry);
    }

    function resetToSetup() {
      document.getElementById("quizActivePanel").classList.add("hidden");
      document.getElementById("quizResultPanel").classList.add("hidden");
      document.getElementById("quizSetupPanel").classList.remove("hidden");
      updateWrongBadges();
    }

    // =========================================================================
    // 7. 오답노트 탭 렌더링 및 초기화(리셋) 기능
    // =========================================================================
    function renderWrongNote() {
      const wrongWords = RAW_VOCAB_DATA.filter((w) => wrongWordIds.has(w.id));
      const grid = document.getElementById("wrongNoteGrid");
      const emptyState = document.getElementById("wrongNoteEmptyState");
      const startBtn = document.getElementById("startWrongNoteQuizBtn");
      const clearBtn = document.getElementById("clearAllWrongBtn");

      if (wrongWords.length === 0) {
        grid.innerHTML = "";
        emptyState.classList.remove("hidden");
        startBtn.disabled = true;
        startBtn.textContent = "오답 전체 다시 풀기";
        clearBtn.classList.add("hidden");
        return;
      }

      emptyState.classList.add("hidden");
      startBtn.disabled = false;
      startBtn.textContent = `오답 ${wrongWords.length}개 다시 풀기`;
      clearBtn.classList.remove("hidden");

      grid.innerHTML = wrongWords
        .map(
          (w) => `
          <div class="bg-white rounded-xl border border-slate-200 p-4 shadow-sm flex items-center justify-between gap-3">
            <div class="space-y-1">
              <div class="font-extrabold text-slate-900 text-base">${w.en}</div>
              <p class="text-sm font-medium text-slate-600">${w.ko}</p>
            </div>
            <div class="flex items-center gap-1.5">
              <button type="button" onclick="speakText('${w.en.replace(/'/g, "\\'")}')" title="발음 듣기" class="p-2 rounded-lg bg-slate-50 hover:bg-indigo-50 text-slate-500 hover:text-indigo-600">
                🔊
              </button>
              <button type="button" onclick="removeWrongWord(${w.id})" title="암기 완료 (삭제)" class="px-2.5 py-1.5 rounded-lg bg-emerald-50 hover:bg-emerald-100 text-emerald-700 text-xs font-bold">
                완료
              </button>
            </div>
          </div>
        `
        )
        .join("");
    }

    function removeWrongWord(id) {
      wrongWordIds.delete(id);
      saveWrongIdsToStorage();
      renderWrongNote();
      showToast("오답노트에서 삭제했습니다.");
    }

    function openResetConfirmModal() {
      if (wrongWordIds.size === 0) return;
      const modal = document.getElementById("resetConfirmModal");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
    }

    function closeResetConfirmModal() {
      const modal = document.getElementById("resetConfirmModal");
      modal.classList.add("hidden");
      modal.classList.remove("flex");
    }

    function confirmResetWrongWords() {
      wrongWordIds.clear();
      saveWrongIdsToStorage();
      closeResetConfirmModal();
      renderWrongNote();
      renderWordList();
      showToast("오답노트가 초기화되었습니다.");
    }

    // =========================================================================
    // 8. 전체 단어장 탭 렌더링
    // =========================================================================
    function toggleMask(type) {
      maskState[type] = !maskState[type];
      const enBtn = document.getElementById("toggleHideEnBtn");
      const koBtn = document.getElementById("toggleHideKoBtn");

      enBtn.className = maskState.en
        ? "px-3 py-2 rounded-xl text-xs font-bold border border-indigo-600 bg-indigo-600 text-white transition-colors"
        : "px-3 py-2 rounded-xl text-xs font-bold border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-700 transition-colors";

      koBtn.className = maskState.ko
        ? "px-3 py-2 rounded-xl text-xs font-bold border border-indigo-600 bg-indigo-600 text-white transition-colors"
        : "px-3 py-2 rounded-xl text-xs font-bold border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-700 transition-colors";

      renderWordList();
    }

    function renderWordList() {
      const keyword = document.getElementById("wordSearchInput").value.toLowerCase().trim();

      const filtered = RAW_VOCAB_DATA.filter((w) => {
        return (
          !keyword ||
          w.en.toLowerCase().includes(keyword) ||
          w.ko.toLowerCase().includes(keyword)
        );
      });

      document.getElementById("filteredListCount").textContent = filtered.length;
      const container = document.getElementById("wordListContainer");

      if (filtered.length === 0) {
        container.innerHTML = `<div class="p-10 text-center text-sm text-slate-400">검색 결과가 없습니다.</div>`;
        return;
      }

      container.innerHTML = filtered
        .map((w, idx) => {
          const isWrong = wrongWordIds.has(w.id);
          return `
            <div class="px-4 py-3 flex items-center justify-between gap-3 hover:bg-slate-50/80 transition-colors">
              <div class="flex items-center gap-3 min-w-0 flex-1">
                <span class="text-xs font-bold text-slate-400 w-7 shrink-0 text-right">${idx + 1}.</span>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-1 sm:gap-4 flex-1 min-w-0">
                  <div onclick="this.classList.toggle('blur-sm')" class="font-extrabold text-slate-900 truncate cursor-pointer select-none ${maskState.en ? "blur-sm" : ""}">
                    ${w.en}
                  </div>
                  <div onclick="this.classList.toggle('blur-sm')" class="text-sm text-slate-600 font-medium truncate cursor-pointer select-none ${maskState.ko ? "blur-sm" : ""}">
                    ${w.ko}
                  </div>
                </div>
              </div>
              <div class="flex items-center gap-1.5 shrink-0">
                <button type="button" onclick="speakText('${w.en.replace(/'/g, "\\'")}')" title="발음 듣기" class="p-1.5 rounded-lg hover:bg-indigo-50 text-slate-400 hover:text-indigo-600">
                  🔊
                </button>
                <button type="button" onclick="toggleWrongFromList(${w.id})" title="오답노트 추가/해제" class="px-2 py-1 rounded-lg text-xs font-bold border ${
                  isWrong
                    ? "bg-rose-50 border-rose-200 text-rose-600"
                    : "bg-white border-slate-200 text-slate-400 hover:text-slate-600"
                }">
                  ${isWrong ? "오답★" : "☆"}
                </button>
              </div>
            </div>
          `;
        })
        .join("");
    }

    function toggleWrongFromList(id) {
      if (wrongWordIds.has(id)) {
        wrongWordIds.delete(id);
        showToast("오답노트에서 해제했습니다.");
      } else {
        wrongWordIds.add(id);
        showToast("오답노트에 추가했습니다.");
      }
      saveWrongIdsToStorage();
      renderWordList();
    }

    // =========================================================================
    // 9. 유틸리티 (영어 음성 읽기 & HTML 이스케이프)
    // =========================================================================
    function speakCurrentWord() {
      const wordObj = quizQueue[currentIndex];
      if (wordObj) speakText(wordObj.en);
    }

    function speakText(text) {
      if (!("speechSynthesis" in window)) return;
      window.speechSynthesis.cancel();
      const cleanText = text.replace(/~/g, "").replace(/-/g, ", ");
      const utter = new SpeechSynthesisUtterance(cleanText);
      utter.lang = "en-US";
      utter.rate = 0.92;
      window.speechSynthesis.speak(utter);
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }
  </script>
</body>
</html>
```