<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>구동사 스피드퀴즈 (Day 50-75)</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            -webkit-user-select: none; -moz-user-select: none; -ms-user-select: none; user-select: none;
            -webkit-touch-callout: none; -webkit-tap-highlight-color: transparent;
            word-break: keep-all; background-color: #f8fafc; font-family: system-ui, -apple-system, sans-serif;
        }
        .card { perspective: 1000px; }
        .card-inner {
            position: relative; width: 100%; height: 320px;
            transition: transform 0.6s; transform-style: preserve-3d; cursor: pointer;
        }
        .card.flipped .card-inner { transform: rotateY(180deg); }
        .card-front, .card-back {
            position: absolute; width: 100%; height: 100%;
            backface-visibility: hidden; display: flex; flex-direction: column;
            align-items: center; justify-content: center; border-radius: 1.5rem;
            padding: 2rem; box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1);
        }
        .card-back { transform: rotateY(180deg); }
        .active-tab { background-color: #4f46e5 !important; color: white !important; }
        .star-checked { color: #fbbf24 !important; fill: #fbbf24 !important; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
    </style>
</head>
<body oncontextmenu="return false">

    <div class="max-w-md mx-auto px-4 py-6">
        <header class="text-center mb-6">
            <h1 class="text-2xl font-black text-indigo-600 tracking-tight italic">구동사 스피드퀴즈</h1>
            <p class="text-[10px] text-slate-400 mt-1 font-bold">DAY 050 - 075</p>
        </header>

        <div class="flex space-x-2 mb-6 overflow-x-auto pb-2 no-scrollbar font-bold text-xs">
            <button onclick="selectWeek('w11')" id="tab-w11" class="week-tab flex-shrink-0 px-4 py-2 bg-white rounded-full shadow-sm border border-slate-100 active-tab">Day 50-55</button>
            <button onclick="selectWeek('w12')" id="tab-w12" class="week-tab flex-shrink-0 px-4 py-2 bg-white rounded-full shadow-sm border border-slate-100">Day 56-60</button>
            <button onclick="selectWeek('w13')" id="tab-w13" class="week-tab flex-shrink-0 px-4 py-2 bg-white rounded-full shadow-sm border border-slate-100">Day 61-65</button>
            <button onclick="selectWeek('w14')" id="tab-w14" class="week-tab flex-shrink-0 px-4 py-2 bg-white rounded-full shadow-sm border border-slate-100">Day 66-70</button>
            <button onclick="selectWeek('w15')" id="tab-w15" class="week-tab flex-shrink-0 px-4 py-2 bg-white rounded-full shadow-sm border border-slate-100">Day 71-75</button>
            <button onclick="selectWeek('total')" id="tab-total" class="week-tab flex-shrink-0 px-4 py-2 bg-white rounded-full shadow-sm border border-slate-100">전체 범위</button>
        </div>

        <div id="setup-screen" class="bg-white rounded-3xl p-8 shadow-xl border border-slate-100 text-center">
            <div id="selected-week-title" class="text-indigo-500 font-black text-xl mb-6 italic tracking-widest uppercase">DAY 50-55</div>
            <div class="space-y-4">
                <button onclick="startQuiz('mild')" class="w-full py-5 bg-emerald-500 text-white rounded-2xl font-black shadow-lg shadow-emerald-100 active:scale-95 transition">순한맛 시작</button>
                <button onclick="startQuiz('spicy')" class="w-full py-5 bg-orange-500 text-white rounded-2xl font-black shadow-lg shadow-orange-100 active:scale-95 transition">매운맛 시작</button>
            </div>
            <div class="mt-8 p-4 bg-slate-50 rounded-xl text-[11px] text-slate-400 text-left leading-relaxed">
                <p class="mb-2 text-indigo-600 font-bold underline">학습 모드 설명</p>
                <p>• <strong>순한맛</strong>: Model examples (교재1)</p>
                <p>• <strong>매운맛</strong>: 위 구성 + Small talk, Cases in point (교재 1, 2, 3)</p>
                <p class="mt-2 text-rose-400 font-bold italic">※ 선택 구간에서 랜덤 10문제가 출제됩니다.</p>
            </div>
        </div>

        <div id="quiz-screen" class="hidden">
            <div class="flex justify-between items-center mb-6 px-2">
                <span id="progress-text" class="px-3 py-1 bg-indigo-100 text-indigo-600 rounded-full text-xs font-bold">1 / 10</span>
                <button onclick="location.reload()" class="text-slate-400 font-bold text-xs uppercase">Exit ✕</button>
            </div>

            <div id="card-container" class="card" onclick="flipCard()">
                <div class="card-inner">
                    <div class="card-front bg-white border border-slate-100">
                        <span class="text-indigo-400 font-black text-[10px] tracking-widest mb-6 uppercase">Korean</span>
                        <p id="q-korean" class="text-lg font-bold leading-snug px-4 text-center"></p>
                        <p class="mt-10 text-slate-300 text-xs font-bold animate-pulse">터치하여 정답 확인</p>
                    </div>
                    <div class="card-back bg-indigo-600 text-white">
                        <button id="star-btn" onclick="toggleStar(event)" class="absolute top-6 right-6 text-white/40 transition-all">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-9 w-9" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                                <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14l-5-4.87 6.91-1.01L12 2z"/>
                            </svg>
                        </button>
                        <span class="text-indigo-200 font-black text-[10px] tracking-widest mb-6 uppercase">English</span>
                        <p id="q-english" class="text-base font-black leading-snug px-4 mb-8 text-center overflow-y-auto max-h-[180px]"></p>
                        <button onclick="event.stopPropagation(); playTTS();" class="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center active:scale-90 transition shadow-inner flex-shrink-0">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
                            </svg>
                        </button>
                        <div id="q-info" class="absolute bottom-6 text-[9px] text-indigo-300 font-bold uppercase tracking-widest italic"></div>
                    </div>
                </div>
            </div>
            <button id="next-btn" onclick="nextQuestion()" class="w-full mt-8 py-5 bg-indigo-600 text-white rounded-2xl font-black shadow-xl hidden active:scale-95 transition">다음 문제 NEXT</button>
        </div>

        <div id="result-screen" class="hidden bg-white rounded-3xl p-6 shadow-xl border border-slate-100">
            <h2 class="text-center font-black text-xl text-slate-800 mb-8 tracking-tighter">학습 완료 리포트</h2>
            <div id="starred-list" class="space-y-4 max-h-[400px] overflow-y-auto pr-2 custom-scroll"></div>
            <button onclick="location.reload()" class="w-full mt-10 py-5 bg-slate-900 text-white rounded-2xl font-bold active:scale-95 transition">메인으로</button>
        </div>
    </div>

    <script>
        const allData = [
            // Day 50 (Provided in prompt)
            {d:50, s:"교재1", k:"처음부터 설탕을 안 넣었으면 더 맛날 텐데요.", e:"This would taste better if you left out the sugar."},
            {d:50, s:"교재1", k:"아몬드 알레르기가 있어서요. 아몬드는 (음식에) 넣지 말아 주시겠어요?", e:"I am allergic to almonds. Can you leave them out?"},
            {d:50, s:"교재1", k:"남자 친구를 어떻게 만났냐고 물으면 그냥 서로가 아는 친구가 소개해 줬다고 말해요. 클럽에서 춤추다가 만났다는 건 이야기 안 합니다. 사람들이 저희를 그렇게 기억하는 건 싫거든요.", e:"Whenever someone asks me how I met my boyfriend, I just say we were introduced by a mutual friend. I leave out the part where we met dancing at a club. That’s not the kind of thing I want people to remember."},
            {d:50, s:"교재1", k:"파티에서 따돌림을 당한 기분이 들더라고.", e:"I felt left out at the party."},
            {d:50, s:"교재1", k:"토마토 파스타 주세요. 그런데 고추는 빼 주실 수 있을까요?", e:"I’d like the tomato pasta, but could you leave out the chili peppers, please?"},
            {d:50, s:"교재1", k:"민수에게 여자 친구와 헤어진 이유를 물었더니 여자 친구의 습관이 거슬린다는 등 주저리주저리 늘어놓았다. 당연히 자신이 바람을 피운 부분은 말하지 않았다.", e:"When I asked Minsu about why he broke up with his girlfriend, he said all kinds of things about her annoying habits. Of course, he left out the part about him cheating."},
            {d:50, s:"교재1", k:"동료들에게 왕따를 당하고 있는 기분이다. 한 번이라도 술 자리에 나를 불러 주면 좋으련만.", e:"I’m feeling left out by my co-workers. I wish they’d invite me out drinking at least once."},
            {d:50, s:"교재2", k:"비프카레가 좀 더 당기는군요. 혹시 청고추는 넣지 말아 주실 수 있을까요? 너무 매운 건 힘들어서요.", e:"I’m leaning towards the beef curry, but could you leave out the green peppers? I can’t really handle lots of spice."},
            {d:50, s:"교재2", k:"물론입니다. 주방장님에게 청고추를 빼고 준비해 달라고 할게요. 채소를 추가하거나 치즈를 넣는 것 같은 다른 변경 사항 있을까요?", e:"Of course. I’ll have the chef prepare it without the peppers. Any other changes, like extra vegetables or cheese?"},
            {d:50, s:"교재2", k:"브리즈번 여행 갔다 온 것 다 이야기해 줘. 하나도 빠짐없이!", e:"Tell me all about your trip to Brisbane. Don’t leave out any details!"},
            {d:50, s:"교재2", k:"날씨가 너무 좋더라. 그런데 가게가 전부 일찍 닫는 걸 알았더라면 좋았을 텐데. 어느 밤에는 술집이 전부 닫아서 편의점에서 맥주를 샀지 뭐야. 아시다시피 영어에서는 대부분의 경우 주어를 생략하지 않잖아요.", e:"You know, in English, we usually shouldn’t leave out the subject."},
            {d:50, s:"교재2", k:"저도 영어 교사로서 그 점 잘 알고 있어요. 하지만 한국어는 그렇지 않거든요. 바로 이런 차이점 때문에 한국 학습자들이 영어를 배우기가 쉽지 않은 것 같아요.", e:"I am well aware of that as an English teacher myself, but that’s not the case in Korean. I would say that’s a difference that makes learning English tricky for most Korean learners."},
            {d:50, s:"교재3", k:"지난달에 남영동 복지관에서 요가 수업을 듣기 시작했다.", e:"I started a yoga class at Namyeong-dong Community Center last month."},
            {d:50, s:"교재3", k:"석 달 전 이 동네로 이사 와서 친한 친구를 만들지 못했기 때문에 요가를 하면 허리 통증도 좋아지고 새로운 사람도 만날 수 있기를 바랐다.", e:"Since I moved to this neighborhood just three months ago and didn’t have any close friends, I hoped yoga would help me ease my back pain and meet new people."},
            {d:50, s:"교재3", k:"하지만 계획대로는 되지 않았다.", e:"However, it hasn’t gone as planned."},
            {d:50, s:"교재3", k:"수업 시간에 몇몇 주부들과 대화를 하긴 하지만, 이들은 같이 점심 먹으러 나갈 때 나를 초대하지 않는다.", e:"Although I chat with some housewives in my class, they go out for lunch without inviting me."},
            {d:50, s:"교재3", k:"(부르지도 않았는데) 가서 분위기를 어색하게 하고 싶지는 않지만, 이럴 때면 정말 소외감이 든다.", e:"I don’t want to invite myself and make things awkward, but I feel really left out when this happens."},

            // Day 51
            {d:51, s:"교재1", k:"딸아이가 실수로 풍선을 손에서 놓아 버렸고 풍선이 둥둥 떠서 하늘로 날아가자 울었어요.", e:"My daughter accidentally let go of the balloon and cried as it floated away into the sky."},
            {d:51, s:"교재1", k:"지금 만나고 있는 사람과 행복하려면 전 연인과 있었던 일을 완전히 잊어야 합니다.", e:"If you want to be happy in your current relationship, you need to let go of what happened with your exes."},
            {d:51, s:"교재1", k:"학생 수가 점점 줄어드니 우리 중 일부는 아무래도 나가야 할 것 같아.", e:"Since there are fewer and fewer students, I’m afraid some of us will have to be let go."},
            {d:51, s:"교재1", k:"잠깐 운전대에서 손을 놓아서 운전면허 시험에서 떨어졌다.", e:"I failed my driving exam after letting go of the wheel for a moment."},
            {d:51, s:"교재1", k:"나는 결국 수년간 버리지 않고 있던 오래된 책을 정리하기로 하고 책들을 도서관에 기부했다.", e:"I finally decided to let go of the old books I’d been hoarding for years and donated them to the library."},
            {d:51, s:"교재1", k:"다른 사람에 대한 안 좋은 감정은 최대한 빨리 털어 버리려고 한다. 쉽지는 않지만, 털어 버리고 나면 마음이 한결 편해진다.", e:"I try to let go of hard feelings toward others as soon as possible. It’s not easy, but I feel better once I let things go."},
            {d:51, s:"교재1", k:"A: 우리 회사가 정말 많이 힘든가 봐.", e:"A: Seems like the company is really struggling."},
            {d:51, s:"교재1", k:"B: 응, 우리 중 일부를 내보내야 할까 봐 걱정이야.", e:"B: Yeah, I'm worried that they might have to let some of us go."},
            {d:51, s:"교재2", k:"이 동굴이 생각했던 것보다 훨씬 더 어둡네. 내 발도 겨우 보일 정도야.", e:"Wow, this cave is a lot darker than I expected. I can barely see my own feet."},
            {d:51, s:"교재2", k:"긴장을 늦추지 마. 한 손으로 가이드 밧줄을 쥐고 있는 동안 손전등 놓으면 안 돼.", e:"Just stay alert, and while you keep one hand on the guide rope, don’t let go of the flashlight."},
            {d:51, s:"교재2", k:"이유는 모르겠지만, 도저히 그녀를 잊을 수가 없어.", e:"I don’t know why, but I just can’t seem to forget her."},
            {d:51, s:"교재2", k:"이봐, 잊어야 해. 전 여자 친구와의 관계는 그만 잊어. 너랑 안 맞는 사람이었고, 더 좋은 사람 만날 수 있어.", e:"Man, you need to move on. Let go of that relationship. She wasn’t good for you, and you can find someone better."},
            {d:51, s:"교재2", k:"Jeff, 미안한 이야기지만, (회사) 상황이 매우 어렵습니다. 그래서 더 이상 함께 할 수 없을 것 같습니다.", e:"Jeff, I am sorry to tell you this, but times are tough, so we’re going to have to let you go."},
            {d:51, s:"교재2", k:"뭐라고요? 너무 갑작스럽네요. 좀 더 자세히 설명해 주세요. 제가 왜 나가야 하죠?", e:"What? This is so out-of-the-blue. I could use a better explanation. Why am I being let go?"},
            {d:51, s:"교재3", k:"올해는 나와 남편에게 있어서 중요한 결정을 하는 해였다.", e:"This has been a year of big decisions for me and my husband."},
            {d:51, s:"교재3", k:"아이를 가지기로 한 것이었다.", e:"We decided to have a baby."},
            {d:51, s:"교재3", k:"처음에는 (임신하려면) 시간이 좀 걸릴 거라고 생각했다. 친구들 대부분이 임신에 어려움을 겪었기 때문이다.", e:"At first, we thought it would take a while because most of our friends had trouble getting pregnant."},
            {d:51, s:"교재3", k:"그런데 우리는 바로 임신에 성공해서 놀랐다.", e:"Surprisingly, though, it happened for us right away."},
            {d:51, s:"교재3", k:"(임신 후) 지금까지는 쉽지 않은 여정이었다.", e:"It’s been quite the journey so far."},
            {d:51, s:"교재3", k:"현재 임신 6개월 째인데 (앞으로) 우리 삶이 어떻게 바뀔지 생각하고 있다.", e:"I’m six months pregnant, and I’ve been thinking about how our life is about to change."},
            {d:51, s:"교재3", k:"우리는 자유와 독립을 상당 부분 포기해야 할 것이다. 예를 들어, 이제 더는 갑작스레 배낭 여행을 가거나 술을 마실 수 없다.", e:"We’re going to have to let go of a lot of our freedom and independence ‒ like, we can’t spontaneously go backpacking or drinking anymore."},
            {d:51, s:"교재3", k:"(그래도) 전반적으로, 미래가 어떻게 펼쳐질지 너무 흥분된다.", e:"Overall, I’m very excited to see what the future brings."},

            // Day 52
            {d:52, s:"교재1", k:"잠깐 이야기 좀 할까요? 우리가 새로운 중국 유통사를 고용하려고 생각 중입니다. 이 회사 CEO가 시내에 있다고 하며 이번 주 목요일 저를 만나 저녁 식사를 하길 원합니다.", e:"Can I talk to you for a second? We are looking at taking on a new Chinese distributor. Their CEO is in town and wants to meet me for dinner this Thursday."},
            {d:52, s:"교재1", k:"A: 혼자서는 몸이 안 만들어지네. 해 볼 건 다 해 봤는데.", e:"A: I can’t seem to get into shape on my own. I’ve tried everything."},
            {d:52, s:"교재1", k:"B: 동네에서 PT 받는 거 생각해 봤어? 돈 안 아까워.", e:"B: Have you looked at getting a personal trainer in your area? They’re worth every penny."},
            {d:52, s:"교재1", k:"A: 사진 동호회에 가입하는 거 생각해 봐. (사진 찍는) 기술을 키우는 데 너무 좋은 방법이거든.", e:"A: You should consider joining the photography club; it’s a great way to improve your skills."},
            {d:52, s:"교재1", k:"B: 고마워. 꼭 고려해 볼게.", e:"B: Thanks. I’ll definitely look at doing that."},
            {d:52, s:"교재1", k:"우리 새 차 사는 거 고려해 봐야 할 것 같아.", e:"Maybe we should look at buying a new car."},
            {d:52, s:"교재1", k:"다른 직장을 구하는 걸 생각해 보렴. 네 경력이면 더 많이 벌 수 있을 거야.", e:"You should look at getting another job. I know you could make more money with your experience."},
            {d:52, s:"교재1", k:"A: 제 아들이 수학 학원에서 어려움을 겪고 있어요. 보니까 친구들이 애를 놀리는 것 같아요.", e:"A: My son’s been having trouble at his math academy. It seems like his classmates are teasing him."},
            {d:52, s:"교재1", k:"B: 다른 학원으로 바꿔 보는 걸 생각해 보셔야겠네요.", e:"B: You should look at changing academies."},
            {d:52, s:"교재1", k:"저희는 한국 시장에서의 철수를 고려하지 않고 있습니다.", e:"We are not looking at withdrawing from Korea."},
            {d:52, s:"교재2", k:"내가 만든 쿠키를 온라인에서 팔아 볼까 생각 중인데, 이 정도면 충분할지 확신이 없네.", e:"I’ve been looking at selling my cookies online, but I’m not really sure they are good enough."},
            {d:52, s:"교재2", k:"걱정 안 해도 될 듯해! 홍보 방법만 찾으면 인기가 많을 거야. 내가 서울에서 먹어 본 쿠키 중 최고거든!", e:"You don’t need to worry about that! As long as you can figure out a way to promote, they’re going to be in high demand. Your cookies are the best I’ve had in Seoul!"},
            {d:52, s:"교재2", k:"의사 선생님 말이 아버지가 완전히 회복하는 데 최소 4개월이 걸린대. 그래서 내 결혼식을 6개월 더 미루는 걸 고민 중이야.", e:"The doctor told me it would take at least four months for my dad to fully recover, so I am looking at postponing my wedding for another six months."},
            {d:52, s:"교재2", k:"어떡해. 결혼식 미루는 게 쉬운 건 아닐 텐데. 그래도 아버지 건강이 더 중요하잖아. 잘한 결정이야.", e:"I’m so sorry to hear that. Having to push your wedding back can’t be easy. But you know, your dad’s health is more important. You’re doing the right thing."},
            {d:52, s:"교재2", k:"93년 식 993 타르가 팁트로닉을 팔까 합니다. 어떻게 판매하는 게 최선일까요? 이베이에서? (아니면) 오토트레이더에서?", e:"I’m looking at selling my 1993 993 Targa Tiptronic. What do you think would be the best way to sell it? Ebay? Autotrader?"},
            {d:52, s:"교재2", k:"가격을 잘 책정하는 게 가장 중요할 듯하네요. 좋은 가격에만 내놓으면 이런 차에 대한 수요는 늘 있으니까요.", e:"I think pricing it right will be the deciding factor. There’s always a market for these cars at the right price."},
            {d:52, s:"교재3", k:"강남에서 수익을 내지 못하는 피부과는 우리가 유일한 것 같습니다.", e:"We seem to be the only skin clinic in Gangnam that isn’t making money."},
            {d:52, s:"교재3", k:"지금보다 나은 마케팅 전략이 필요하며, 직원들 교육도 더 시킬 필요가 있습니다.", e:"I know we could use a better marketing strategy, and we need to train our staff more."},
            {d:52, s:"교재3", k:"우리 스스로 상황을 개선시킬 수 있다고 생각하지만, 조만간 나아지지 않으면 전문 컨설팅을 받는 것을 고려해야 할 수도 있습니다.", e:"I think we can turn it around ourselves, but if things don’t get better soon, then I’m afraid we will have to look at getting some professional consulting."},
            {d:52, s:"교재3", k:"고려해 봐야 할 수도 있겠지만, 솔직히 그런 비싼 서비스에 돈을 지불하는 것이 망설여집니다.", e:"Honestly, I’m hesitant to pay for that kind of overpriced service, though it may be something we need to look at."},
            {d:52, s:"교재3", k:"혹시 다른 좋은 생각 있으신 분 있을까요?", e:"Does anyone else have any bright ideas?"},

            // Day 53
            {d:53, s:"교재1", k:"선임 컨설턴트들은 경험이 부족하다는 이유로 신입 컨설턴트를 좀 낮게 보곤 합니다.", e:"Senior consultants often look down on the new recruits for their lack of experience."},
            {d:53, s:"교재1", k:"저는 부자 동네에서 성장을 하면서 중고품 구매는 별로라고 배웠어요.", e:"Growing up in a wealthy neighborhood, I was taught to look down on thrift shopping."},
            {d:53, s:"교재1", k:"밖에서 혼밥 하는 것을 안 좋게 보는 사람들이 있다.", e:"There are some people who look down on eating out alone."},
            {d:53, s:"교재1", k:"그녀는 대학을 안 나온 사람을 얕잡아 본다.", e:"She looks down on people who haven’t gone to college."},
            {d:53, s:"교재1", k:"저희 부모님은 패스트푸드를 안 좋게 생각하고 꼭 유기농만을 먹어야 한다고 해요.", e:"My parents look down on fast food and insist on eating only organic."},
            {d:53, s:"교재1", k:"제 남동생은 여전히 중고차 구매를 안 좋게 생각합니다. 요즘은 중고차 구매가 꽤나 흔한 일인데 말이죠.", e:"My brother still looks down on buying second-hand cars, even though it’s pretty common nowadays."},
            {d:53, s:"교재2", k:"예전에는 뉴욕 사람들이 시골 출신을 얕잡아 보는 일이 흔했습니다. 하지만 이제 많이 나아졌습니다. 전반적으로 다양성을 중요하게 생각하지요. 한국에도 이런 선입견이 존재하나요?", e:"It used to be common for New Yorkers to look down on people from the countryside. It’s gotten better, though. We mostly appreciate diversity. Does that prejudice exist in Korea, too?"},
            {d:53, s:"교재2", k:"좀 민감한 주제이긴 한데 수천 년 동안 지역 간의 경쟁 구도가 존재해 왔습니다. 이런 태도를 바꾸기란 어렵죠.", e:"It’s kind of a sensitive topic, but I’d say so, we’ve had these regional rivalries for thousands of years. It’s hard to change such attitudes."},
            {d:53, s:"교재2", k:"Charles만 그런 건 아닐 거야. 많은, 아니 대부분 신경외과 의사들이 다른 전공의들 보다 자신들이 더 훌륭하다고 생각할 거야.", e:"It’s not just Charles. Lots of, or maybe most, neurosurgeons think they’re better than other specialties."},
            {d:53, s:"교재2", k:"맞아. 그런데 응급실에 근무하는 우리의 가치를 낮게 본다는 건 믿기 힘들어. 우리가 하는 일이 정말 중요하다는 걸 알아야 해.", e:"You’re right, but I can’t believe they look down on us in emergency medicine. They must know how important our work is."},
            {d:53, s:"교재2", k:"직업적으로 잠수를 할 건 아니잖아. 중고 장비 사는 걸 너무 안 좋게 생각하지 마. 전문 잠수사들처럼 최고 사양 제품은 필요 없어.", e:"You’re not going to dive professionally or anything. Don’t look down on buying used gear. You don’t need top-of-the-line products, like professionals do."},
            {d:53, s:"교재2", k:"안 돼. 완전 새것을 살 거야. 다른 사람들이 버리는 걸 사고 싶지는 않아.", e:"No way. I’d rather buy it all brand new. I don’t want stuff other people are throwing away."},
            {d:53, s:"교재3", k:"20년간 택시 기사 일을 하면서 제가 하는 일, 즉 사람들을 제시간에 A 지점에서 B 지점으로 데려다주는 일에 자긍심을 가지고 있습니다.", e:"Having worked as a cab driver for 20 years, I take pride in what I do ‒ getting people from Point A to Point B on time."},
            {d:53, s:"교재3", k:"천직이라는 생각이 듭니다.", e:"I feel like this is my calling."},
            {d:53, s:"교재3", k:"하지만 택시 기사를 좀 낮게 보는 분들이 있습니다. 우리를 특별한 기술이 없거나 전형적인 지루한 나이 든 사람들로 봅니다.", e:"However, it is true that there are some people out there who look down on cab drivers, seeing us as unskilled or stereotypical boring old guys."},
            {d:53, s:"교재3", k:"그런데 도쿄는 다릅니다.", e:"It’s not like this in Tokyo."},
            {d:53, s:"교재3", k:"제가 도쿄에 갔을 때 기사님들의 복장에 상당히 놀랐습니다.", e:"When I went there, I was blown away by how they carry themselves."},
            {d:53, s:"교재3", k:"정장을 차려입고 장갑을 낍니다. 자동문이 딸린 멋진 차를 운행합니다.", e:"They dress up in suits and gloves, and they always have nice cars with automatic doors."},
            {d:53, s:"교재3", k:"도쿄 승객들은 택시 기사라는 직업을 존중하는 것 같습니다. 그들의 급여가 이를 말해 줍니다.", e:"Tokyo passengers seem to respect the job, and the pay reflects that, too."},

            // Day 54
            {d:54, s:"교재1", k:"마시고 있던 찻잔 안을 들여다보니 밑바닥에 원두가 있더라고.", e:"When I looked into the cup of tea I was drinking, I actually found a coffee bean at the bottom."},
            {d:54, s:"교재1", k:"휴대폰 속도가 느려지는 것 같으면 새 휴대폰을 장만하는 것을 진지하게 생각해 보는 게 좋을 듯해.", e:"If you think your phone is getting slow, maybe you should look into getting a new one."},
            {d:54, s:"교재1", k:"손전등을 사용해 등산로에 있는 어두운 동굴 안을 들여다보았다.", e:"I used my flashlight to look into the dark cave on the hiking trail."},
            {d:54, s:"교재1", k:"곤충 날개에 있는 비늘의 자세한 패턴을 보기 위해 현미경 안을 들여다보았다.", e:"I looked into the microscope to see the detailed patterns of scales on the insect wings."},
            {d:54, s:"교재1", k:"A: Kyle이 최근에 의기소침한 이유를 모르겠습니다.", e:"A: I’m not sure why Kyle has been feeling so down lately."},
            {d:54, s:"교재1", k:"B: 제가 한번 살펴보고 Kyle 엄마에게 전화해 보겠습니다.", e:"B: I’ll look into it and give his mom a call."},
            {d:54, s:"교재1", k:"제가 전기차를 살까 진지하게 고민하고 있어요. 그렇게 큰돈을 쓰고 싶지는 않지만 지구 온난화에 대한 죄책감이 들어서요.", e:"I’m looking into buying an electric car. I don’t want to spend all that money, but I feel guilty about global warming."},
            {d:54, s:"교재2", k:"안녕하세요. 다름이 아니라 택배가 아직 도착하지 않았습니다. 주문을 넣을 때는 오늘 아침에 도착할 거라고 했거든요.", e:"Hello. I just wanted to let you know the package hasn’t been delivered yet. When I placed the order, it said it should arrive sometime this morning."},
            {d:54, s:"교재2", k:"불편을 드려 죄송합니다, 고객님. 문제를 살펴본 후에 오늘 낮 12시 전에 연락드려도 될까요?", e:"Sorry for the inconvenience, sir. Do you mind if we look into the matter and contact you before noon today?"},
            {d:54, s:"교재2", k:"근무 시간도 줄고 해서, 밤에 영어 수업을 들을까 진지하게 고민 중이야.", e:"Now that I am working fewer hours, I have been looking into taking night English classes."},
            {d:54, s:"교재2", k:"굳이 그럴 필요는 없을 듯해. 김재우 선생님 온라인 수업을 들을 수 있는데 굳이 오프라인 수업을 들을 이유가 없잖아.", e:"Don’t bother. There is no point in taking offline classes when you have Jaewoo Kim’s online lectures."},
            {d:54, s:"교재2", k:"여보, 우리 엄마가 다음 달에 무릎 수술을 받으시잖아. 근데 그동안 진우를 누구한테 봐 달라고 해야 할지 모르겠어.", e:"Honey, you know my mom is having knee surgery next month. I am not sure who I should ask to take care of Jinwoo in the meantime."},
            {d:54, s:"교재2", k:"그럼 아이 돌보미를 고용하는 걸 진지하게 고민해 봐야겠다. 다만, 돈이 좀 많이 들 수는 있을 거야.", e:"Maybe we should look into hiring a sitter, then. The only thing is, that’s probably gonna cost us a small fortune."},
            {d:54, s:"교재3", k:"오늘 밤에 나가서 놀래?", e:"Hey, do you want to go out tonight?"},
            {d:54, s:"교재3", k:"안 돼... 근데 너 어젯밤에도 나가지 않았어? 무슨 일 있어?", e:"I can’t… but didn’t you go out last night? What’s going on with you?"},
            {d:54, s:"교재3", k:"솔직히 요즘 집에 가기가 너무 싫어. 혼자 너무 오래 살았더니 너무 외롭다. 텅 빈 집에 들어가는 게 너무 우울해.", e:"Honestly, I just hate going home these days. After living alone for so long, it feels so lonely. Walking into an empty house is depressing."},
            {d:54, s:"교재3", k:"음, 반려견을 키워 보면 어떨까.", e:"Hmm, maybe you should look into getting a dog."},
            {d:54, s:"교재3", k:"나름 괜찮은 생각인 듯하네. 우리 아파트에서 강아지 키우는 걸 허용하는지 알아봐야겠다. 그랬으면 좋겠어.", e:"You know what, that’s not a bad idea. I’ll find out if my apartment building lets us keep dogs. Hopefully they do."},

            // Day 55
            {d:55, s:"교재1", k:"결혼식 연주곡 목록 작성을 마쳤습니다. 살짝 한번 보시고 원하시는 결혼식 분위기와 어울리는지 확인해 주시겠어요?", e:"I’ve just finished putting together the playlist for your wedding. Could you look it over and see if it matches the vibe you’re going for?"},
            {d:55, s:"교재1", k:"물론이죠. 어서 보고 싶네요! 만들어 주셔서 고맙습니다.", e:"Absolutely. I can’t wait to check it out! Thanks for putting this together."},
            {d:55, s:"교재1", k:"제 여동생을 위해 요리할 때는 음식 재료에 기재된 영양 성분을 꼼꼼히 확인합니다. 글루텐이 들어 있는 건 사용하면 안 됩니다. 그랬다가는 동생이 알레르기 반응을 보이게 될 거예요.", e:"When I’m cooking for my sister, I always look carefully through the nutrition facts on my ingredients. I can’t use anything with gluten, or she’ll have an allergic reaction."},
            {d:55, s:"교재1", k:"내가 과제 한 거 훑어봐 주고 잘못된 거 있는지 확인 좀 해 줘.", e:"I need you to look over my assignment for me and check if anything is wrong."},
            {d:55, s:"교재1", k:"판매하시는 산악자전거에 관심 있습니다. 그런데 사진상으로는 자세히 보이지 않습니다. 혹시 이번 주말에 만나서 제가 한번 전체적으로 볼 수 있을까요?", e:"I’m interested in the mountain bike you have for sale. However, I can’t see many details in your photos. Could we maybe meet this weekend so I can look it over?"},
            {d:55, s:"교재1", k:"내가 쓰던 전화기를 팔기 전에 혹시 개인 정보가 남아 있을까 싶어서 마지막으로 한 번 더 전화기를 꼼꼼하게 살펴보는 게 좋겠다고 생각했다.", e:"Before selling my old phone, I decided it was a good idea to look through it one last time for any personal information."},
            {d:55, s:"교재1", k:"다행히 (사건이 발생한) 지역에 CCTV가 몇 개 있었다. 형사가 몇 시간짜리 보안 영상을 자세히 살펴보았고 강도 사건과 관련된 몇 가지 단서를 찾았다.", e:"Luckily, there were several security cameras in the area. The detective looked through hours of security footage and found some clues about the robbery."},
            {d:55, s:"교재2", k:"Jeff, 이 추천서 훑어보고 수정했으면 하는 게 있으면 알려 주세요.", e:"Jeff, feel free to look over this letter of recommendation and let me know if there’s anything you want me to change."},
            {d:55, s:"교재2", k:"물론이죠! 언뜻 본 바로는 촉박한 마감 시간을 맞추는 능력에 대한 내용을 추가하면", e:"Sure! At first glance, I think adding something about my ability to meet tight deadlines could really help my chances."},
            {d:55, s:"교재2", k:"메뉴판을 다 봤는데요. 채식주의자가 먹을 만한 건 별로 안 보이네요. 비건 메뉴가 있을까요?", e:"I’ve looked through the menu and can’t see much in the way of vegetarian meals. Do you have any vegan options available?"},
            {d:55, s:"교재2", k:"사실 메뉴판에 안 적혀 있지만 비건 피자가 있습니다. 어떠실까요?", e:"Actually, we do have an off-menu vegan pizza. How does that sound?"},
            {d:55, s:"교재2", k:"안녕, Carrie! 잘 지냈어? 나가서 샐러드나 먹으면서 이야기하자.", e:"Hey Carrie! How are you? Let’s go out and catch up over some salads."},
            {d:55, s:"교재2", k:"사실, 너한테 말할 것이 있어. 술 한잔하면서 이야기하는 게 좋을 것 같아. 남편 휴대폰을 보다가 뭘 발견했거든….", e:"Actually, I have something to share with you, and maybe it should be over drinks. I was looking through my husband’s phone and I found something..."},
            {d:55, s:"교재3", k:"마포에 있는 한샘 가구 매장에 다녀왔다.", e:"I went to check out a Hanssem furniture store in Mapo."},
            {d:55, s:"교재3", k:"팸플릿을 자세히 보다가 완벽한 의자를 찾았다.", e:"I was looking through the pamphlet and found the perfect chair."},
            {d:55, s:"교재3", k:"딱 내가 원했던 거였다.", e:"It was exactly what I wanted."},
            {d:55, s:"교재3", k:"직원에게 볼 수 있냐고 물었더니, 다 판매가 되었단다!", e:"When I asked the clerk if I could see it, he told me they were sold out!"},
            {d:55, s:"교재3", k:"언제 다시 입고될지조차 모른다고 했다.", e:"They weren’t even sure when it would be back in stock."},
            {d:55, s:"교재3", k:"딱 그 모델을 너무 원했기 때문에 무척 실망스러웠다.", e:"I was pretty disappointed because I had my heart set on that specific piece."},
            {d:55, s:"교재3", k:"다시 원점으로 돌아가서 찾아야 할 것 같다.", e:"I guess I’m back to square one."},
            {d:55, s:"교재3", k:"내일 강남에 있는 다른 한샘 매장에 가서 재고가 있기를 기대해 봐야겠다.", e:"Tomorrow, I’ll try my luck at another store in Gangnam."},
            {d:55, s:"교재3", k:"어쩌면 더 좋은 것이 있을지도 모르니 말이다.", e:"Maybe they’ll have something even better."},

            // Day 56
            {d:56, s:"교재1", k:"A: 자기야, 위를 봐!", e:"A: Honey, look up!"},
            {d:56, s:"교재1", k:"B: 우와! 별똥별이네! 소원 빌어!", e:"B: Wow! A shooting star! Make a wish!"},
            {d:56, s:"교재1", k:"침대에 누워 위쪽을 보면 여름이 온 것을 알 수 있습니다. 천장에 모기가 있으니까요.", e:"I know summer is here because every time I look up from my bed, there’s a mosquito on the ceiling."},
            {d:56, s:"교재1", k:"A: 콘서트 티켓이 아직 남아 있을까?", e:"A: Do you think the concert still has tickets left?"},
            {d:56, s:"교재1", k:"B: 모르지. 한번 찾아보자.", e:"B: I don’t know. Let’s look it up."},
            {d:56, s:"교재1", k:"A: 드디어 희망이 보이기 시작해. 출판사에서 내 소설 관련 제안이 왔거든.", e:"A: Things are finally starting to look up for me. I finally got an offer on my novel from a publisher."},
            {d:56, s:"교재1", k:"B: 너무 잘됐다!", e:"B: I’m so happy for you!"},
            {d:56, s:"교재1", k:"영화관에서 앞자리에 앉는 건 너무 싫다. 영화 상영 내내 올려다보고 있으면 목이 아프다.", e:"I hate sitting in the front row of the movie theater. Looking up the whole time makes my neck hurt."},
            {d:56, s:"교재1", k:"온라인에서 (그 식당을) 검색해 봤는데, 네이버 지도에 나오지 않았다.", e:"I looked it up online, but it didn’t come up on Naver Map."},
            {d:56, s:"교재1", k:"암호 화폐가 전망이 좋아. 투자한 것을 계속 가지고 있는 게 좋을 거야.", e:"Things are looking up for cryptocurrency. You may want to hold on to your investments."},
            {d:56, s:"교재1", k:"승진한 이후로 일이 잘 풀리고 있습니다.", e:"Things have been looking up ever since I got promoted."},
            {d:56, s:"교재2", k:"이번 주말에 할 게 없어서 너무 괴로웠어. 어느 순간, 침대 옆 탁자에 놓인 시계를 쳐다봤는데 5분도 안 흘렀더라고. 5시간은 지난 것 같았는데!", e:"I had nothing to do this weekend, and it was torture. At one point, I looked up at the clock on my bedside table, and not even five minutes had passed. It had felt like five hours!"},
            {d:56, s:"교재2", k:"우와, 정말? 나는 주말에 집에 있는 게 너무 좋은데. 너 꽤나 외향적이구나.", e:"Wow, really? I love staying home during the weekends. You must be pretty extroverted."},
            {d:56, s:"교재2", k:"이 작가에 대해 들어 보셨어요? 이분 책을 읽고 인터넷에서 다른 작품을 검색해 봤는데 전혀 못 찾았어요.", e:"Have you heard of this author? After reading his book, I tried to look up some of his other works online, but I couldn’t find anything."},
            {d:56, s:"교재2", k:"한번 볼게요. 아, 여기 있네요. 신규 작가네요. 이 작품이 데뷔작이고요.", e:"Let me try. Oh, here we are. He’s a new author and this is his debut novel."},
            {d:56, s:"교재2", k:"이봐, 너 드디어 취업했다며! 드디어 희망이 보이기 시작하는 듯하네.", e:"Hey, I heard you finally got a job! Looks like things are finally looking up for you."},
            {d:56, s:"교재2", k:"맞아! 이런 순간이 오지 않을 줄 알았는데, 내가 꿈꾸던 직장을 드디어 구했어.", e:"You got that right! I thought it was never going to happen, but finally, I got my dream job."},
            {d:56, s:"교재3", k:"할머니가 힘든 시간을 보내고 계신다.", e:"My grandmother has been having a hard time."},
            {d:56, s:"교재3", k:"몇 년 전, 할머니는 폐암 진단을 받으셨다.", e:"A few years ago, she was diagnosed with lung cancer."},
            {d:56, s:"교재3", k:"당시에는 잘 이겨 내셨고 잘 극복하셔서 완치가 되셨다.", e:"That time, she was able to tough it out and make it through with a clean bill of health."},
            {d:56, s:"교재3", k:"하지만 몇 달 전에 의사 선생님들로부터 재발했다는 얘기를 들었는데, 이번에는 상황이 낙관적이지 않다.", e:"However, a few months ago, the doctors told her it had come back, and now things just aren’t looking up for her."},
            {d:56, s:"교재3", k:"마지막 항암치료로도 암세포를 전부 없애지 못해서, 좀 더 집중적인 치료 방법을 고려하고 있는 상황이다.", e:"This last round of chemo didn’t kill all of the cancer cells, so they are looking at more intensive options."},
            {d:56, s:"교재3", k:"하지만 할머니 연세가 많아서 이번에도 잘 이겨 내실 수 있을지 모르겠다.", e:"But grandma’s getting older, and I just don’t know if she’s going to be able to pull through this time around."},

            // Day 57
            {d:57, s:"교재1", k:"매듭을 풀기 위해서는 먼저 양쪽 끝을 좀 느슨하게 해야 해.", e:"In order to untie the knot, you need to loosen up both ends first."},
            {d:57, s:"교재1", k:"운동 전에는 근육을 풀어 주기 위해 스트레칭 하는 것이 중요하다.", e:"Stretching is important to loosen up your muscles before a workout."},
            {d:57, s:"교재1", k:"선생님은 아이들의 긴장을 풀어 주기 위해 농담으로 수업을 시작했다.", e:"The teacher started class with a joke to loosen everyone up."},
            {d:57, s:"교재1", k:"(학기가 시작되고) 몇 주가 지나자, 학생들의 긴장이 풀리고 수업 시간에 말을 좀 더 많이 하기 시작했다.", e:"After a few weeks, the students started to loosen up and talk more in class."},
            {d:57, s:"교재1", k:"얽힌 머리카락을 풀려면 듬성듬성한 빗을 사용하면 돼.", e:"You can use a wide tooth comb to loosen up tight curls."},
            {d:57, s:"교재1", k:"내가 너무 말이 없어 보여서 미안해. 새로운 사람들 옆에 있으면 긴장이 풀리고 편해지는 데 시간이 좀 걸려.", e:"Sorry if I seem quiet. It takes time for me to loosen up and feel comfortable around new people."},
            {d:57, s:"교재1", k:"술을 한잔하면 긴장이 풀리는 데 도움이 될 때가 있어.", e:"Sometimes having a drink can help you to loosen up."},
            {d:57, s:"교재2", k:"이봐. 와인 한잔하면 긴장이 풀리고, (사람들과) 어울리는 데도 도움이 될 거야.", e:"Come on. A glass of wine will help you loosen up, unwind and fit in."},
            {d:57, s:"교재2", k:"고맙지만 괜찮아. 사실 술을 딱 끊었거든. 술 안 마시고도 어울리며 재미있게 놀 수 있어.", e:"I’m good, thanks. I actually quit drinking cold turkey. I can fit in and have fun without it just fine."},
            {d:57, s:"교재2", k:"하루에 아홉 시간을 책상 앞에 앉아 있어서인지 살이 찐 기분이야. 어젯밤에는 맥주 몇 잔 마셨는데도 벨트를 좀 풀어야만 했어.", e:"I feel like I’ve gained some weight from sitting at a desk for nine hours a day. I had to loosen up my belt last night after just a few beers."},
            {d:57, s:"교재2", k:"내가 볼 때는 야식이 문제인 듯해. 야식을 줄이는 게 좋을 것 같은데. 어차피 책상 앞에 앉아 있는 걸 피할 수는 없으니까.", e:"Late-night snacking is more to blame, I think. You would be better off cutting down on that. You can’t really avoid sitting at your desk, anyway."},
            {d:57, s:"교재2", k:"난 평생을 너무 진지하다는 이야기를 들었어. 어떻게 해야 좀 덜 진지해질 수 있을까?", e:"My whole life I’ve been told I’m too serious. How can I change that and lighten up?"},
            {d:57, s:"교재2", k:"솔직히 나도 그렇게 느꼈어. 넌 친구들이랑도 농담도 잘 안 하고 너 자신에게도 너무 엄격해. 가끔은 긴장을 좀 풀어야 할 필요가 있지 않을까? 항상 너무 진지하면 사람들을 불편하게 할 수 있거든.", e:"Honestly, yeah. I’ve noticed that, too. You don’t often joke around with your friends, and you’re very strict with yourself. It’s okay to loosen up sometimes, right? Being too serious all the time can make people uncomfortable."},
            {d:57, s:"교재3", k:"이 스트레칭은 허벅지 뒤쪽 근육을 풀어 주고 허리 통증을 완화시켜 줍니다.", e:"This stretch loosens up your hamstrings and eases back pain."},
            {d:57, s:"교재3", k:"등을 바닥에 대고 누워, 한쪽 다리를 굽히고 발을 바닥에 대세요. 그리고 다른 쪽 다리를 들어올리세요.", e:"Lie on your back, one leg bent, foot on the floor, and lift the other leg."},
            {d:57, s:"교재3", k:"손을 무릎 뒤로 가져가 깍지 끼세요. 그러고는 무릎을 가슴쪽으로 부드럽게 당기세요.", e:"Clasp your hands behind the knee, gently pulling it towards your chest."},
            {d:57, s:"교재3", k:"20~30초 동안 그 동작을 유지한 후 다리를 바꾸세요.", e:"Hold it there for 20-30 seconds before switching to your other leg."},
            {d:57, s:"교재3", k:"숨을 깊이 쉬시고, 몸은 계속 이완시켜 주세요.", e:"Breathe deeply, keeping your body relaxed."},
            {d:57, s:"교재3", k:"집에서 좀 더 연습하시면 다리와 등의 긴장이 풀릴 겁니다.", e:"Practice this some more at home and you’ll really loosen up your legs and back."},
            {d:57, s:"교재3", k:"자, 이제 다음 자세로 넘어가겠습니다.", e:"Okay, let’s move on to the next position."},

            // Day 58
            {d:58, s:"교재1", k:"꿀이 떨어져서 차를 만드는 데 설탕을 쓸 수밖에 없었어요. 그런데 설탕이 더 맛있더라고요!", e:"When we ran out of honey, we had to make do with sugar for our tea. It turned out that sugar tastes better!"},
            {d:58, s:"교재1", k:"새 안경을 사고 싶었지만 가격을 보고 나니… 있는 걸로 버텨야겠어.", e:"I wanted to get new glasses, but after looking at those prices... I guess I’ll make do with my old ones."},
            {d:58, s:"교재1", k:"오늘 교실 컴퓨터가 안 켜지더라고요. 그래서 어쩔 수 없이 칠판이랑 보드 마커로 수업을 진행해야만 했답니다.", e:"My classroom computer would not turn on today, so I had to make do with the whiteboard and board markers to run my lesson."},
            {d:58, s:"교재1", k:"노트북이 고장 나서 아쉬운 대로 휴대폰을 쓸 수밖에 없었다. 휴대폰으로 숙제하려니 정말 힘들었다.", e:"After my laptop broke, I had to make do with my phone. It was really hard to do schoolwork on it."},
            {d:58, s:"교재1", k:"아쉽지만 이 방에 만족하자. 너무 까다롭게 굴건 없잖아.", e:"Let’s just make do with this. We don’t need to be picky."},
            {d:58, s:"교재2", k:"갤럭시 신규 휴대폰이 12월이나 되어야 나올 듯하네. 그때까지는 아쉬운 대로 지금 휴대폰으로 견뎌야 할 것 같아.", e:"Looks like the new Galaxy phone won’t be available until December, so I think I’ll have to make do with what I have until then."},
            {d:58, s:"교재2", k:"그냥 아이폰으로 바꾸는 게 어때? 다음 달에 아이폰 신규 모델이 나오거든. 솔직히 네가 삼성 폰만 고집하는 이유를 모르겠어.", e:"Why don’t you just switch to the iPhone, then? They’re coming out with a new model just next month. I don’t really get why you insist on using Samsung phones, honestly."},
            {d:58, s:"교재2", k:"이 조리법대로 하려면 헤비크림이 있어야 하는데, 집에 하나도 없네. 아쉽지만 일반 우유를 써야 할 듯해.", e:"This recipe calls for heavy cream, but we don’t have any. I guess we’ll have to make do with regular milk."},
            {d:58, s:"교재2", k:"아, 일반 우유로는 안 될 텐데. 지난번에 일반 우유로 대신했더니 그 맛이 안 나더라고. 빨리 가서 헤비크림 사 올게. 금방 갔다 올게.", e:"Ugh, I don’t think regular milk is gonna do it. Last time I used it as a substitute, my food didn’t taste quite right. I will go grab some heavy cream real quick. Be right back."},
            {d:58, s:"교재2", k:"이제 더 이상 새 옷은 안 사기로 했어. 그냥 있는 옷으로 버티려고 해. 옷을 제작하는 데 어떤 것들이 들어가는지 안 이상, 내가 입는 것에 좀 더 의식을 가지게 돼.", e:"I’ve decided not to buy any more new clothing. I’ll just try to make do with what I have. Now that I know what goes into making clothes, I’m becoming mindful of what I wear."},
            {d:58, s:"교재2", k:"이제서야 정신을 차리는구나. 의류 제작이 환경에 미치는 영향을 생각해 봐.", e:"Now you’re finally starting to get it. Just think about what clothes manufacturing really does to the environment."},
            {d:58, s:"교재3", k:"한국에 사는 건 저에게 정말 멋진 경험입니다.", e:"Living in Korea has been a great experience for me."},
            {d:58, s:"교재3", k:"한국 음식도 너무 좋고, 한국 문화와 역사도 매력적입니다. 남편 가족들은 늘 사랑스럽고 저를 환영해 줍니다.", e:"I love Korean food; I’m fascinated by the culture and history; and my husband’s family has always been lovely and welcoming."},
            {d:58, s:"교재3", k:"하지만 한 가지 어려운 점이 있습니다. 바로 신발 사는 것입니다.", e:"However, there is one thing that I have trouble with: buying shoes."},
            {d:58, s:"교재3", k:"제 발이 미국인 기준으로도 조금 큰데, 다시 말해 한국인 기준으로는 매우 크다는 말이죠.", e:"My feet are a little bit big by American standards, which means that they’re huge by Korean standards."},
            {d:58, s:"교재3", k:"260을 신는데, 남자 신발로는 보통 사이즈이지만 여자는 아닙니다.", e:"I wear 260, which is a normal size for men’s shoes, but not for women’s."},
            {d:58, s:"교재3", k:"제 사이즈에 맞는 예쁜 신발을 찾는 건 거의 불가능합니다.", e:"Finding cute shoes in my size is nearly impossible."},
            {d:58, s:"교재3", k:"대부분의 경우, 마음에 들지 않는 스타일에 만족할 수밖에 없었습니다. 제 사이즈 신발의 경우 다른 선택지가 없기 때문이죠.", e:"A lot of the time, I’ve had to make do with styles I don’t love simply because there’s nothing else available in my size."},

            // Day 59
            {d:59, s:"교재1", k:"우리 집 개가 밤새 나한테 신호를 보낸다. 먹을 것도 있고 물도 있다. (산책을 시켜 줬기 때문에) 밖에 나가지 않아도 된다. 무슨 말을 하려는 건지 알아들을 수 있으면 좋으련만.", e:"My dog has been trying to get my attention all night. He has food and water. He doesn’t need to go outside. I wish I could make out what he’s trying to tell me."},
            {d:59, s:"교재1", k:"해마다 시력이 나빠지고 있어요. 이번에는 차트에 있는 글자가 하나도 안 보이더라고요.", e:"My vision is getting worse every year. This time I couldn’t make out any of the letters on the chart."},
            {d:59, s:"교재1", k:"나는 일부 영국 악센트를 알아듣기가 더 힘들다. (그래서) 캐나다 친구들과 이야기할 때 가장 편하다.", e:"Some English accents are harder to make out for me. I’m most comfortable speaking with my Canadian friends."},
            {d:59, s:"교재1", k:"기차가 들어오는 순간에 KTX 역사 안내방송이 나왔다. 그래서 소음 때문에 무슨 내용인지 알아들을 수가 없었다.", e:"The announcement on the KTX platform came on just as the train was pulling in, so I couldn’t make out what it said over the noise."},
            {d:59, s:"교재1", k:"가끔은 상사가 내게 원하는 게 뭔지 이해하기 어려울 때가 있어. 내 생각에는 그가 이메일을 쓰는 데 20초도 안 걸리는 것 같아.", e:"Sometimes, I can hardly make out what my boss wants me to do. I don’t think he spends more than 20 seconds writing an e-mail."},
            {d:59, s:"교재1", k:"내 스스로의 감정을 파악하기 힘들 때가 있다. 일기를 쓰면 생각을 더 명확하게 정리하는 데 도움이 된다.", e:"It’s hard to make out my own feelings sometimes. Journaling helps me better clarify my thoughts."},
            {d:59, s:"교재2", k:"콜라가 함께 나오는 2번 콤보 주세요.", e:"I’ll have a #2 combo with a Coke."},
            {d:59, s:"교재2", k:"죄송한데, 한 번 더 말씀해 주시겠어요? 구급차가 지나가서 못 들었어요.", e:"I’m sorry; could you repeat that? I couldn’t make it out because of the ambulance passing by."},
            {d:59, s:"교재2", k:"내 친구 휴대폰 글자가 정말 작아. 어떻게 글자를 알아보는지 모르겠어.", e:"The text on my friend’s phone is so small. I don’t know how she can make out any of the words."},
            {d:59, s:"교재2", k:"있잖아. 나도 예전에 우리 아들 휴대폰 봤을 때 똑같은 생각을 했거든. 근데 지금은 익숙해져서 내 것도 작게 해 뒀어.", e:"You know what? I used to think the same thing when I looked at my son’s phone. Now I’m so used to it, I even made mine smaller."},
            {d:59, s:"교재2", k:"이 그림 안에 코끼리가 있다고 하지 않았어? 도저히 못 찾겠어.", e:"Didn’t you mention that this picture has an elephant in it? I can’t seem to find it."},
            {d:59, s:"교재2", k:"눈을 찌푸리면 뒷배경에 있는 코끼리가 보일 거야. 그래도 안 보이면 눈 검사 받아야 할지도….", e:"If you squint, you can make out an elephant in the background. If you still can’t see it even after squinting, then maybe you need to have your eyes checked…"},
            {d:59, s:"교재3", k:"배우들이 1800년대 정통 영어를 쓰고 있네. 나도 원어민이지만 60%밖에 못 알아듣겠다.", e:"The actors are using authentic 1800s English. Even though I’m a native speaker, I can only make out about 60% of what they say."},
            {d:59, s:"교재3", k:"뭐라고? 진심이야? 너 콜로라도 출신이지 않아? 넌 다 알아들어야지. 이해가 안 된다.", e:"What? Are you serious? You were born in Colorado, weren’t you? That means you’re supposed to understand everything. That doesn’t make any sense to me."},
            {d:59, s:"교재3", k:"하하. 왜 그렇게 생각하는지는 알겠어. 근데 한국 사극을 생각해 봐. 너는 사극 볼 때 내용을 100% 다 이해하니? 단어 하나하나 전부?", e:"Haha. I see where you’re coming from, but think about Korean historical dramas. Do you understand 100% of what goes on? Every single word?"},
            {d:59, s:"교재3", k:"음… 네 말이 맞네. 사극 볼 때는 나도 놓치는 경우가 있지. 그래, 내가 졌다.", e:"Well… I guess you’re right about that. Even I feel a bit lost sometimes in those historical dramas. Okay, I guess you got me on this one."},

            // Day 60
            {d:60, s:"교재1", k:"아내가 지난주 결혼기념일을 깜박했다. 나는 괜찮았다. 하지만 아내는 이를 만회하기 위해 나에게 플레이스테이션 5를 사주었다.", e:"My wife forgot our anniversary last week. I didn’t mind, but she bought me a PlayStation 5 to make up for it."},
            {d:60, s:"교재1", k:"허비한 시간을 만회할 수는 없다. 단지 미래에 더 잘할 수 있을 뿐이다.", e:"You can’t make up for lost time. You can only do better in the future."},
            {d:60, s:"교재1", k:"(제) 아이들과 저는 토요일에 소풍을 가기로 되어 있었지만 (토요일에) 하루 종일 비가 왔어요. (소풍 대신) 밤에 아늑하게 영화를 보면서 이를 만회했습니다.", e:"The kids and I had a picnic planned for this Saturday, but it rained all day. I made up for it by having a cozy movie night."},
            {d:60, s:"교재1", k:"전기차는 운영과 유지에 비용이 더 적게 든다. 하지만 구매자들은 장기적인 시각으로 볼 필요가 있다. 유지비 절감이 초기 비용을 상쇄하려면 5년 정도 걸리기 때문이다.", e:"Electric vehicles are cheaper to run and maintain, but buyers need a long-term perspective. It takes about five years for the savings to make up for that upfront cost."},
            {d:60, s:"교재1", k:"어제 모임에 못 가서 너무 미안해. 브런치 모임 때 만회할 수 있으면 좋겠다. 내가 살게.", e:"I’m very sorry for missing our meet-up yesterday; I hope I can make up for it when we meet for brunch. It’ll be on me."},
            {d:60, s:"교재1", k:"아들 야구 경기를 놓쳤다. 하지만 경기 후에 데리고 나가서 아이스크림을 사 줌으로써 만회하려고 했다.", e:"I missed my son’s baseball game, but I tried to make up for it by taking him out for ice cream afterward."},
            {d:60, s:"교재1", k:"지역 사회에 봉사하려는 저의 노력이 별것 아닌 것 알고 있습니다. 하지만 문제 청소년이었던 시절을 만회하기 위한 제 나름의 방법입니다.", e:"I know my effort to serve the community isn’t much, but it’s my way of trying to make up for my years as a troubled youth."},
            {d:60, s:"교재1", k:"내가 늦잠을 자 버리다니! 나 회의에 못 가. 나 대신 회의 참석해 주면 어떻게든 내가 꼭 만회할게.", e:"I can’t believe I woke up so late. I can’t make it to the meeting. If you could cover for me, I promise I’ll make up for it somehow."},
            {d:60, s:"교재2", k:"네 생일 파티에 못 가서 미안해.", e:"I’m sorry I couldn’t make it to your birthday party."},
            {d:60, s:"교재2", k:"걱정 마. (농담 섞인 말투로) 오늘 저녁 사 주면 만회가 되잖아.", e:"Don’t worry. You can make up for it by buying me dinner tonight."},
            {d:60, s:"교재2", k:"우리 장인 장모님이 5만 달러를 들여 집에 태양광 패널을 설치하셨어. 전기료 절약으로 설치비 뽑는 데 최고 25년 걸린다는 계산이셨대.", e:"My parents-in-law just spent $50,000 installing solar panels on their house. They calculated that it will take up to 25 years to make up for the cost in electricity bill savings."},
            {d:60, s:"교재2", k:"그때쯤이면 거의 100세가 되시겠네! 그때도 건강하시길 바란다. 그분들의 건강을 위해 건배!", e:"They’ll be almost 100 years old by then! I hope they can stay healthy that long. Cheers to their health!"},
            {d:60, s:"교재2", k:"허리케인 때문에 우리 크루즈 여행이 취소됐어. 내년에 다시 일정을 잡을 수 있도록 바우처를 주겠대.", e:"Our cruise is cancelled due to the hurricane, and they’ve offered us a voucher to reschedule it for next year."},
            {d:60, s:"교재2", k:"그렇구나. 음, 그냥 환불받을래. 내년에 크루즈 여행을 한다 해도 올해 휴가를 대신 할 수는 없잖아. 그 돈으로 다른 걸 하자.", e:"I see. Well, I’d rather just get a refund. Next year’s cruise can’t make up for this year’s vacation. We can use that money to do something else."},
            {d:60, s:"교재3", k:"어제 점심 시간에 이야기를 나누던 중, 사무실 매니저인 Sarah가 워라밸 이야기를 꺼냈다.", e:"We were chatting during our lunch break yesterday when Sarah, the office manager, brought up the topic of work-life balance."},
            {d:60, s:"교재3", k:"“저에게는 일과 개인 생활의 균형이 너무 중요해요.”라고 했다.", e:"“For me, it’s crucial to balance work and personal life,” she said."},
            {d:60, s:"교재3", k:"“추가 근무는 너무 스트레스예요. (그렇게 되면) 제 시간이 없고 휴식을 취할 시간도 부족해져요.”", e:"“Working extra hours is stressful; it feels like there’s never enough time for myself or to relax.”"},
            {d:60, s:"교재3", k:"나도 끄덕였다. “너무 맞는 말이에요. 초과 근무 수당을 받는다 해도 가족과의 시간이나 취미를 놓치는 것을 만회할 수는 없어요.”", e:"I nodded and said, “Totally agree. Getting paid more for overtime doesn’t make up for missing out on family time or hobbies.”"},
            {d:60, s:"교재3", k:"다른 사람들도 일 외적으로 자신을 위한 시간을 갖는 게 중요하다는 데 동의했다.", e:"Others agreed, saying it’s important to have time for yourself outside of work."},
            {d:60, s:"교재3", k:"이 주제에 대해 우리가 모두 같은 생각이라 다행이다.", e:"I’m glad we are all on the same page on this topic."},

            // Day 61
            {d:61, s:"교재1", k:"아빠가 쓰는 공구들 가지고 장난 그만 좀 쳐! 위험한 것들이 있단 말이야.", e:"Don’t mess around with your dad’s tools! Some of them are dangerous."},
            {d:61, s:"교재1", k:"제가 음악가는 아니지만 시간이 날 때면 드럼을 가지고 노는 걸 좋아합니다.", e:"I’m not a musician, but I like to mess around with[on] the drums when I can."},
            {d:61, s:"교재1", k:"오후 내내 보고서 마무리는 안 하고 휴대폰 하는 데 시간을 허비했다.", e:"I spent the whole afternoon messing around with my phone instead of finishing my report."},
            {d:61, s:"교재1", k:"미안해. (네) 기분 상하게 할 의도는 없었어. 그냥 장난친 거라고.", e:"I’m sorry. I didn’t mean for you to take that as an insult. I was just trying to mess around."},
            {d:61, s:"교재1", k:"그 둘은 그냥 재미로 만나는 거야. 둘 다 당장은 사귄다는 걸 알릴 마음이 없어.", e:"They’re just messing around; neither of them is planning on making it official anytime soon."},
            {d:61, s:"교재1", k:"휴대폰 그만 만지작거려. 이제 자러 가야 할 시간이야.", e:"Stop messing around with your phone. It’s time to go to bed."},
            {d:61, s:"교재1", k:"제 아들이 시험공부를 해야 함에도 비디오 게임을 하면서 계속 빈둥거리네요.", e:"My son keeps messing around with video games when he should be studying for his exams."},
            {d:61, s:"교재1", k:"Andrew, 동생 좀 그만 놀리렴. 또 한 번 울리면 아빠한테 이른다.", e:"Stop messing around with your brother, Andrew. If you make him cry again, I’m telling your dad."},
            {d:61, s:"교재1", k:"이제 여러 이성을 만나는 것도 지겹습니다. 정착해서 몇 년 안에 결혼하고 싶네요.", e:"I am tired of messing around. I want to settle down and get married within the next few years."},
            {d:61, s:"교재2", k:"너희들 그룹 프로젝트 마무리하는 데 얼마나 걸렸어?", e:"How long did it take for you guys to finish the group project?"},
            {d:61, s:"교재2", k:"10시간 정도. 근데 계속해서 작업을 한 건 아니야. 끝나갈 무렵에는 슬슬 놀면서 했어.", e:"About 10 hours, but it wasn’t like we were working the whole time. Near the end, we were pretty much just messing around."},
            {d:61, s:"교재2", k:"정말 이 머리 스타일 나한테 안 어울리는 거 같아? 여자 친구는 귀엽다고 했거든.", e:"Do you really think this hairstyle looks bad on me? My girlfriend said it looks cute."},
            {d:61, s:"교재2", k:"아니야. 그냥 농담한 거야. 귀여워.", e:"No. I was just messing around. It’s cute."},
            {d:61, s:"교재2", k:"이제 더 이상 이런 연애 안 할래. 나랑 결혼 안 할 거면 우리 끝내자.", e:"I am done messing around. If you are not going to marry me, then we are through."},
            {d:61, s:"교재2", k:"내가 결혼을 원하지 않는다고 해서 집중을 안 하는 건 아니잖아. 결혼하지 않고도 서로에게 충실할 수는 없을까?", e:"Just because I don’t want to get married, that doesn’t mean I’m messing around. Can’t we be committed to each other without making things official?"},
            {d:61, s:"교재3", k:"자, 이제 신년도 되었으니 나쁜 습관 세 가지를 고치기로 결심했다.", e:"Well, it’s the start of a new year, and I’ve decided to work on three of my bad habits."},
            {d:61, s:"교재3", k:"우선 나는 회사에 제시간에 출근하는 것을 정말 못한다.", e:"First of all, I’m terrible at getting to work on time."},
            {d:61, s:"교재3", k:"늦는 경우가 많아서 이 때문에 여러 번 지적을 받았다.", e:"I’m usually late and have been reprimanded multiple times because of it."},
            {d:61, s:"교재3", k:"솔직히 출근하기가 너무 싫어서 출근 전에 30분 정도 뭉그적거리는 버릇이 있다.", e:"Honestly, before leaving for work, I tend to mess around for like 30 minutes because I just don’t want to go."},
            {d:61, s:"교재3", k:"두 번째로 여가 시간을 좀 더 효과적으로 보낼 필요가 있다.", e:"Second, I need to use my free time more effectively."},
            {d:61, s:"교재3", k:"최근에는 퇴근 후에 아무 생각 없이 유튜브를 보거나 SNS를 하게 된다.", e:"Lately, when I get home from work, I just end up mindlessly watching YouTube or checking social media."},
            {d:61, s:"교재3", k:"이런 무의미한 시간을 좀 더 나은 사람이 될 수 있는 취미에 쓰면 더 좋다는 것을 알고 있다. 하지만 노력을 해도 잘 안된다.", e:"I know my time could be better spent on hobbies that make me a better person, but I just can’t get myself to do them."},
            {d:61, s:"교재3", k:"마지막으로 제때 취침을 해야겠다.", e:"Last, I’m going to start going to bed on time."},
            {d:61, s:"교재3", k:"수면 부족으로 건강이 나빠지고 있다.", e:"A lack of sleep has been taking a toll on my health."},

            // Day 62
            {d:62, s:"교재1", k:"공연 때 대사 몇 개를 잘못 말했지 뭐야.", e:"During the play, I messed up several of my lines."},
            {d:62, s:"교재1", k:"올림픽에서는 설사 실수를 하더라도 아무 일 없었다는 듯 행동해야 해.", e:"When you mess up in the Olympics, you’re supposed to act gracefully about it."},
            {d:62, s:"교재1", k:"내가 제일 좋아하는 음식이 프라이드치킨인데, 먹을 때마다 속이 뒤집어진다는 점이 문제야.", e:"My favorite food is fried chicken, but it messes up my stomach every time."},
            {d:62, s:"교재1", k:"연습하는 동안 계속 이 춤 동작을 실수하게 된다. 이번 주말 무대에서도 내가 실수할까 봐 우리 팀원들이 걱정하고 있다.", e:"I keep messing up this particular dance move during practice. My team is getting worried that I might mess up on stage this weekend, too."},
            {d:62, s:"교재1", k:"내 머리 좀 만지지 마. (자꾸 만지면) 엉망이 될 거야. 아침에 20분이나 들여서 머리 예쁘게 만졌단 말이야.", e:"Stop touching my hair. You are gonna mess it up. I spent 20 minutes this morning getting it just right."},
            {d:62, s:"교재1", k:"그가 취소하는 바람에 제 스케줄 전체가 꼬여 버렸습니다.", e:"His cancellation has messed up my whole schedule."},
            {d:62, s:"교재1", k:"예상치 못한 일이 생겨 일상이 꼬이는 건 싫다.", e:"I don’t like when unexpected things mess up my routine."},
            {d:62, s:"교재2", k:"Nick, 나 실수한 것 같아. 여자 친구에게 내 폰을 보여 주고 있는데, 다른 여자가 내게 메시지를 보냈어.", e:"Nick, I think I messed up. While I was letting my girlfriend look at my phone, another girl messaged me."},
            {d:62, s:"교재2", k:"버너폰을 가지고 다녀야 한다고 내가 말했잖아!", e:"I told you to carry a burner phone!"},
            {d:62, s:"교재2", k:"생일이라고 해서 케이크를 만들어 주려 하다가, 베이킹파우더를 너무 많이 넣는 바람에 망쳤네요.", e:"I tried to make you a cake for your birthday, but I messed it up by putting in too much baking powder."},
            {d:62, s:"교재2", k:"그래도 만들어 주려고 한 게 정말 고맙군요. 이 케이크 너무 “고마워서” 먹을 수가 없네요. 대신 아이스크림 먹으러 가요.", e:"How sweet of you for trying, though. I “appreciate” this cake too much to eat it. Let’s go get ice cream, instead."},
            {d:62, s:"교재2", k:"아메리카노 사 왔어.", e:"I bought you an Americano."},
            {d:62, s:"교재2", k:"아, 미안해. 나 커피 마시면 안 돼. 커피를 안 좋아하는 게 아니고, 카페인을 섭취하면 머리가 아프거든.", e:"Oh, I’m sorry. I can’t have any coffee. It’s not that I don’t like coffee. It’s just that caffeine messes me up."},
            {d:62, s:"교재3", k:"나는 해외여행을 할 때 시차 때문에 힘든 일이 잘 없다.", e:"I normally don’t suffer from jet lag when I travel abroad."},
            {d:62, s:"교재3", k:"이유는 잘 모르겠지만, 아마 다른 나라에 간다는 게 너무 설레서일지도 모르겠다.", e:"I’m not sure why, though; maybe because I’m always excited to be in a different country."},
            {d:62, s:"교재3", k:"하지만 지난달 사장님으로부터 업무 회의차 토론토 출장을 가야 한다는 말을 들었고, 그날 밤 바로 출발해야 한다고 했다.", e:"However, last month I was told by my boss that I needed to fly to Toronto for a business conference, and that I would need to leave that night."},
            {d:62, s:"교재3", k:"회의 준비는커녕 집에 가서 짐을 챙길 시간도 거의 없었다.", e:"I barely had time to go home and pack, let alone prepare for business meetings."},
            {d:62, s:"교재3", k:"4일 동안 토론토에 있었고 회의는 잘 끝났지만, 출장에서 돌아온 후 계속 수면이 엉망인 상태가 이어지고 있다.", e:"I was there for four days and the meetings went fine, but my sleep has been messed up ever since I got back."},

            // Day 63
            {d:63, s:"교재1", k:"음악 좀 바꿔 줄래? 기분이 우울해지잖아.", e:"Can you change the music? It’s messing with my mood."},
            {d:63, s:"교재1", k:"더 이상 Brandon이랑은 엮이기 싫어(안 놀아). 내 화를 돋워 싸움을 시작하게 하는 말만 한다니까.", e:"I don’t mess with Brandon anymore. He knows exactly what to say to rile me up and start a fight."},
            {d:63, s:"교재1", k:"저는 출근할 때 더 이상 버스는 안 탑니다. 예측이 어렵고 (버스 타서) 지각한 적이 너무 많습니다.", e:"I don’t mess with the bus system anymore to get to work. It’s unpredictable and it made me late too many times."},
            {d:63, s:"교재1", k:"그냥 한 말이야. 너무 예민하게 굴지 마.", e:"I was just messing with you. Don’t be so sensitive."},
            {d:63, s:"교재1", k:"이봐, 내 카메라 설정 건드린 거야? 새로 찍은 사진이 죄다 과다 노출로 나오잖아.", e:"Hey, did you mess with the settings on my camera? All my new photos are overexposed."},
            {d:63, s:"교재1", k:"늦은 시간에 커피 마시지 말아야겠어. 수면에 방해가 돼.", e:"I have to stop drinking coffee late; it messes with my sleep."},
            {d:63, s:"교재1", k:"더 이상 술은 안 마십니다. 술 마셔서 좋을 게 하나도 없는 것 같아서요.", e:"I don’t mess with alcohol anymore. It just seems like nothing good ever comes out of drinking."},
            {d:63, s:"교재1", k:"식중독 걸린 이후로는 여행 중에 길거리 음식은 안 먹습니다.", e:"Ever since I got food poisoning, I don’t mess with street food on my travels."},
            {d:63, s:"교재1", k:"제 친구는 자기가 일본인인 양 메뉴판을 읽지 못하는 척하면서 식당 직원을 골탕 먹이는 버릇이 있습니다. 멍청한 녀석이죠.", e:"My friend likes to mess with servers by pretending he’s Japanese and can’t read the menu. He’s kind of a jerk."},
            {d:63, s:"교재1", k:"내가 나가 있는 동안 누가 내 태블릿 건드린 거야? 내가 다운 받지도 않은 앱이 엄청 있네.", e:"Who messed with my new tablet while I was gone? There’s a bunch of apps that I didn’t download on it."},
            {d:63, s:"교재1", k:"주방에 있는 분은 건드리면 안 된다는 걸 비싼 대가를 치르고 알게 되었어요. 다음 날 식중독으로 병원 신세를 지게 되었습니다.", e:"I learned the hard way not to mess with kitchen staff. I ended up in the hospital with food poisoning the next day."},
            {d:63, s:"교재2", k:"다음 …시에 …하자, …알았지?", e:"Let’s… at… o’clock… next… okay?"},
            {d:63, s:"교재2", k:"뭐라고? 끊겨서 들려. 지하라서 신호가 끊기는 것 같아. 내려서 다시 전화할게.", e:"Sorry? You’re breaking up. I think being underground is messing with my signal. I’ll call you back when I get off."},
            {d:63, s:"교재2", k:"내일 만우절이라 학생들 좀 골탕 먹이려고요.", e:"I am going to mess with my students tomorrow for April Fool’s Day."},
            {d:63, s:"교재2", k:"진짜요? 어떤 계획인가요? 저도 같이 아이들 놀려 볼까 싶네요.", e:"Oh really? What do you have planned? Maybe I’ll get in on it with you."},
            {d:63, s:"교재2", k:"Johnny가 뭐라고 했는지 들었어? 누가 걔 좀 혼내 줘야 해.", e:"Did you hear what Johnny said? Someone should teach him a lesson."},
            {d:63, s:"교재2", k:"걔는 건들지 마. 이 동네에서 제일 센 녀석들이랑 친구니까.", e:"Don’t mess with him. He’s friends with some of the strongest guys in town."},
            {d:63, s:"교재3", k:"안녕하세요, 여러분! 오 박사님이 오늘 함께 해 주셨습니다. 알코올 섭취와 과음의 기준에 대해 한 말씀해 주실 겁니다. 박사님, 시작하시죠.", e:"Hello, everyone! Dr. Oh is with us today to teach us a bit about alcohol consumption, and how much is too much. Doctor, please go ahead."},
            {d:63, s:"교재3", k:"감사합니다. 아시다시피 많은 한국인이 퇴근 후 술 한잔하면서 긴장을 푸는 것을 좋아하지만, 문제는 말씀하신 것처럼, 어느 정도가 과한 것일까요?", e:"Thank you. As we all know, a lot of Koreans like to kick back with a few drinks after getting off work, but the question is, as you said, how much is too much?"},
            {d:63, s:"교재3", k:"사실 술은 조금만 마신다고 해도 너무 자주 마실 경우에는 건강에 해롭습니다.", e:"Actually, consuming even a little alcohol too frequently can have negative effects on our health."},
            {d:63, s:"교재3", k:"우선 수면의 질을 떨어뜨립니다.", e:"First and foremost, alcohol really messes with your quality of sleep."},
            {d:63, s:"교재3", k:"술을 먹어야겠다면 주 1회로 제한해야 하고, 적당히 마셔야 합니다.", e:"If you feel the need to indulge, you should limit yourself to drinking once a week, and in moderation."},

            // Day 64
            {d:64, s:"교재1", k:"오늘 밤에 나와. 파티 안 가면 후회할 거야.", e:"Hey, come out tonight. You don’t want to miss the party."},
            {d:64, s:"교재1", k:"A: 아파서 지난 주말 콘서트에 못 갔다며. 맞아?", e:"A: I heard you were sick and couldn’t make it to the concert last weekend. Is that right?"},
            {d:64, s:"교재1", k:"B: 응. 정말 가고 싶었는데 전날 독감에 걸렸어.", e:"B: Yeah. I was really looking forward to it, but I got the flu the day before."},
            {d:64, s:"교재1", k:"A: 정말 안됐다! 너무 좋은 기회를 놓쳤네! 정말 멋진 시간이었는데.", e:"A: Too bad! You really missed out! It was an amazing time."},
            {d:64, s:"교재1", k:"지민 씨, 토요일 회의하기 전에 아팠다면서요. 걱정 마세요. (회의 때) 이렇다 할 특별한 내용은 없었어요.", e:"Hey Jimin, I heard you got sick before Saturday’s meeting. Don’t worry. You didn’t miss out on anything."},
            {d:64, s:"교재1", k:"파티를 즐길 수 있는 기회 혹은 상사랑 술 마실 수 있는 기회를 놓치고 싶지 않거든.", e:"I don’t want to miss out on the party or on getting to drink with the boss."},
            {d:64, s:"교재1", k:"A: 우리 가족들이 하와이에 가는데, 나는 일이 바쁘다고 했어.", e:"A: My family is going to Hawaii, but I told them I was too busy at work."},
            {d:64, s:"교재1", k:"B: 뭐라고? 하와이 여행을 마다하는 게 말이 돼?", e:"B: What? Why would you want to miss out on a trip to Hawaii?"},
            {d:64, s:"교재1", k:"이건 너무 중요한 기회야! 절대로 그냥 보내지 않을 거야.", e:"This is a huge chance! I’m not going to miss out on it."},
            {d:64, s:"교재1", k:"아파서 스키 여행 갈 수 있는 기회를 놓치다니. 너무 속상해!", e:"I can’t believe I missed out on the ski trip because I was sick. What a bummer!"},
            {d:64, s:"교재2", k:"도산대로에서 하는 Montana Choi의 파티에 꼭 와. 인맥을 쌓을 수 있는 기회를 놓치면 안 되니까.", e:"You have to come to Montana Choi’s party on Dosan Street. You don’t want to miss out on a chance to network."},
            {d:64, s:"교재2", k:"알아. 나도 꼭 가서 그분과 친해지고 싶었어. 근데 내 스케줄을 확실히 모르겠어. 수요일까지 알려줘도 돼?", e:"I know. I was really hoping to go and get acquainted with him. I’m still not sure about my schedule, though. Can I let you know by Wednesday?"},
            {d:64, s:"교재2", k:"회식은 나랑 안 맞아. 상사가 소주를 강요하는 게 너무 싫거든.", e:"Team dinners aren’t really for me. I don’t like that supervisors insist on me drinking soju."},
            {d:64, s:"교재2", k:"나도 마찬가지야. 나도 회사 회식 가는 거 싫어. 그래도 흥미로운 소소한 이야기를 놓치고 싶지 않아서 여전히 가긴 해.", e:"Same here. I don’t like going out to company dinners, either. But I still go because I don’t want to miss out on the juicy small talk."},
            {d:64, s:"교재2", k:"못 오실 줄 알았더니 오셔서 다행입니다. (이번 행사를) 꼭 경험하시길 바랐거든요. 멋진 안경도 보시고 패션 쪽 사람들과도 어울릴 좋은 기회일 거예요.", e:"Well, I’m glad you could make it. I didn’t want you to miss out. It will be a good chance to check out these amazing glasses and mingle with people in the fashion industry."},
            {d:64, s:"교재2", k:"팝업 행사 초대해 줘서 고맙습니다. 진짜 기대했습니다. 그나저나 안경테 추천해 주실 만한 것 있을까요?", e:"Thanks for inviting me to the pop-up event. I was really looking forward to it. Are there any particular frames you would recommend, by the way?"},
            {d:64, s:"교재3", k:"아무래도 SNS를 완전히 끊어야 할 것 같다. 특히 인스타그램을 말이다.", e:"I feel like I should quit social media altogether, especially Instagram."},
            {d:64, s:"교재3", k:"친구들이 끊임없이 휴가를 보내거나 밤에 나가서 노는 걸 보면 다른 사람들은 인생을 충분히 즐기는데 나만 소외된 느낌이 든다.", e:"Seeing my friends constantly on holiday or enjoying nights out can make me feel like I am missing out while others are living their life to the fullest."},
            {d:64, s:"교재3", k:"최근 우연히 보게 된 기사를 한번 보자.", e:"Take a look at this article I recently came across."},
            {d:64, s:"교재3", k:"내용은 이렇다. “SNS는 사람들에게 비현실적인 기대를 갖게 하고, 자존감이 낮아지게 만든다. 인스타그램 때문에 여성들이 자신의 외모가 부족하다고 느끼게 된다.”", e:"It goes like this: “Social media posts can also set unrealistic expectations and create feelings of low self-esteem. Instagram easily makes girls and women feel as if their bodies aren’t good enough.”"},
            {d:64, s:"교재3", k:"여성으로서 이 기사에서 여자가 한 말에 너무 공감이 간다. 여러분은 어떤가?", e:"As a woman, I couldn’t agree more with what she said in the article. How do you feel?"},

            // Day 65
            {d:65, s:"교재1", k:"A: Haley, 어젯밤 데이트는 어땠어?", e:"A: Haley, how was your date last night?"},
            {d:65, s:"교재1", k:"B: 너무 좋았어. 저녁 먹고, 조용한 와인바로 이동해서 몇 시간 동안 이야기를 나누었어. 이 남자가 내가 찾던 남자라는 생각이 들어.", e:"B: It was amazing. We had dinner and moved on to a quiet wine bar where we talked for hours. I really think this guy is the one."},
            {d:65, s:"교재1", k:"지하철에서 우연히 전 여자 친구를 마주쳤는데도 아무렇지도 않더군요. 그제서야 이제는 잊고 새출발해도 되겠구나 싶었습니다.", e:"I knew I was ready to move on when I ran into my ex on the subway and I felt completely normal around her."},
            {d:65, s:"교재1", k:"저는 하나의 업무를 완료하지 못하면 다음 일로 넘어가지 못하는 사람입니다. 멀티태스킹에 능한 사람이 아닙니다.", e:"I’m the kind of person who can’t move on until I completely finish a task. I’m not a multi-tasker."},
            {d:65, s:"교재1", k:"뉴욕에 3년 살았는데, 정말 좋은 경험이었습니다. 하지만 이젠 다른 도시에 가서 살 때가 된 것 같아요.", e:"I’ve lived in New York for three years and I’m really glad for the experience. But now, I think I am ready to move on."},
            {d:65, s:"교재1", k:"답을 모르겠으면, 다음 문제로 넘어갔다가 쉬운 것을 다 풀고 난 후에 다시 풀어 봐.", e:"When you don’t know the answer to a question, move on and try again when you’ve finished the easier ones."},
            {d:65, s:"교재1", k:"Sarah가 이번 주말에 소개팅하기로 했어. 전 남자 친구를 굉장히 빨리 잊는 것 같아.", e:"Sarah’s going on a blind date this weekend. I guess she moves on really fast."},
            {d:65, s:"교재1", k:"스캔들 이후에 그의 팬 중 많은 이들의 마음이 이미 떠난 상태다.", e:"Following the scandal, many of his fans have already moved on."},
            {d:65, s:"교재2", k:"이제 다음으로 넘어가도 될 것 같네요. 다음 슬라이드 띄우겠습니다.", e:"I think we’re ready to move on, so I’ll just pull up the next slide."},
            {d:65, s:"교재2", k:"잠시만요. 배터리 셀 부분을 좀 더 자세히 설명해 주실 수 있을까요? 그 부분이 조금 이해가 안 돼서요.", e:"Wait a second. Can you elaborate more on battery cells? You lost me a bit there."},
            {d:65, s:"교재2", k:"어젯밤에 Jeff랑 Hailey를 데리고 나가서 저녁 식사했다면서? 어땠어? 오늘 아침에 보니 Jeff 몰골이 말이 아니던데.", e:"I heard you took Jeff and Hailey out to dinner last night. How did it go? Jeff was looking pretty rough this morning when I saw him."},
            {d:65, s:"교재2", k:"응, 맞아. 1차로 삼겹살 먹고 2차는 공덕역에 있는 ‘언포게터블’이라는 바에 갔어. Jeff가 고주망태가 되어 여자들에게 추파를 던지기 전까지는 좋았는데 말이야. Hailey는 엄청 화가 났지.", e:"Yeah, I did. We first went out for pork belly before moving on to a bar named “Unforgettable” at Gongdeok station. We were having a good time until Jeff got totally wasted and started hitting on some women. Hailey was furious."},
            {d:65, s:"교재2", k:"아직 지원이에게 감정이 남아 있는 거니? 벌써 6개월이 지났잖아. 과거에 연연하지 말고 새출발해야지.", e:"Are you still upset about Jiwon? It’s been six months already. You can’t let the past get in the way. It’s time to move on."},
            {d:65, s:"교재2", k:"그게 말처럼 쉽지가 않아. 그녀를 잊을 수가 없어. 헤어진 건 너무 큰 실수였다는 생각 밖에 안 들어.", e:"I wish it was that easy. I can’t get over her. All I can think about is what a huge mistake I made."},
            {d:65, s:"교재3", k:"예전에는 Lady Gaga의 엄청난 팬이었다. 하지만 최근 앨범은 그냥 쉽게 돈 벌려고 만든 느낌이다.", e:"I used to be a huge fan of Lady Gaga, but her latest album just feels like a cash grab."},
            {d:65, s:"교재3", k:"이제 그녀의 전성기는 끝난 것 같다. 왜 많은 팬들이 마음이 떠나고 있는지 알겠다.", e:"It looks like her peak time in the spotlight is over, and I can see why many fans are moving on."},
            {d:65, s:"교재3", k:"그녀는 더 이상 음악계에서 의미 있는 역할을 하지 못하는 듯하다.", e:"She just doesn’t seem to play a real role in the music scene anymore."},
            {d:65, s:"교재3", k:"팬들과도 너무 동떨어져 있는 것 같다. 특히 SNS에서의 적극적인 활동이 너무 부족하다.", e:"It seems like she’s lost touch with fans, especially with her lack of engagement on social media."},
            {d:65, s:"교재3", k:"최근에는 예술적인 완성도를 유지하기보다는 돈 버는 데 더 집중하는 것 같아서, 정말 실망스럽다.", e:"Lately, it feels like she’s more focused on making money than maintaining her artistic integrity, which has really disappointed me."},

            // Day 66
            {d:66, s:"교재1", k:"내 의상 어때? 진짜 경찰관처럼 보일까?", e:"What do you think of my costume? Could I pass for a real police officer?"},
            {d:66, s:"교재1", k:"네가 수염 기르면 아빠라고 해도 믿을 거야.", e:"If you grew a mustache, you could definitely pass for your dad."},
            {d:66, s:"교재1", k:"제가 이 조선시대 가구의 복제품을 가지고 있는데, 대부분 사람들은 진짜 골동품이라고 해도 믿을 겁니다.", e:"I have this replica piece of Joseon Dynasty furniture. It could definitely pass for an authentic antique to most people."},
            {d:66, s:"교재1", k:"그는 정상적인 은행원이자 남편인 척 거짓 삶을 살았다. 아무도 그가 사이코패스인 줄은 몰랐다.", e:"He was living his life, passing for a normal banker and husband. No one knew he was actually a psychopath."},
            {d:66, s:"교재1", k:"민수는 영어를 너무 잘해서 재미 교포라고 해도 믿을 것이다.", e:"Minsu’s English is so good that he can pass for a Korean-American."},
            {d:66, s:"교재1", k:"굉장히 아껴 쓴 시계라 새 제품이라고 해도 믿을 겁니다. 박스 개봉하고 거의 사용하지 않았거든요.", e:"This gently-used watch could pass for new. It’s barely been out of its box."},
            {d:66, s:"교재1", k:"저는 파리에서 자랐습니다. 어떤 곳이건 여행 중에 새로운 장소에서 튀지 않고 묻어 가는 건 어려울 수 있지만, 파리 현지인처럼 보이고 싶거나 편안한 여행을 원한다면 알아 둬야 할 몇 가지가 있습니다. 로지 베이커리에서는 가장 신선한 바게트를 살 수 있습니다. 친구들과 나눠 먹을 수 있는 타르트도 살 수 있고, 출근 전에 간단하게 먹을 크루아상을 살 수도 있으며, 방과 후 간식을 먹을 수 있는 곳이기도 합니다.", e:"I grew up in Paris. It can be difficult to fit into any new place while traveling, but there are a few things I think you should know if you’re trying to pass for a Paris local or simply want to have a smooth trip. The Rouge Bakery is where you can get the freshest baguettes. It’s also a spot to buy tarts to share with friends, grab a quick croissant before work, and eat a snack after school."},
            {d:66, s:"교재2", k:"너 영어를 너무 잘해서 원어민이라고 해도 믿겠어. 영미권 국가에는 한 번도 안 가 봤다고 하지 않았니? 그럼 영어를 어디에서 익힌 거야?", e:"Your English is so good that you could almost pass for a native speaker. Didn’t you mention that you’ve never been to any English-speaking countries? Where did you pick up your English, then?"},
            {d:66, s:"교재2", k:"그렇게 말해 줘서 고마워. 주로 미드 보면서 익혔어. 근데 서울에 영국인 친구들도 좀 있어서 이 친구들과 어울린 게 큰 도움이 되었어.", e:"Thank you for saying so. I mostly picked it up from watching American shows, but I’ve got some British friends in Seoul, and hanging out with them has really helped."},
            {d:66, s:"교재2", k:"그분이 50대 후반이라는 것이 믿기지 않아. 틀림없이 피부관리를 정말 잘했을 거야. 서른이라고 해도 믿겠다.", e:"I can’t believe she is in her late 50s. She obviously has taken such good care of her skin. She could even pass for 30."},
            {d:66, s:"교재2", k:"내 말이. 보니까 강남에 있는 고급 피부과에서 비싼 시술을 받는 듯해. 나도 그럴 형편이 되면 좋으련만.", e:"Totally. Apparently, she is getting some expensive treatments from a posh skin clinic in Gangnam. I wish I could afford that, too."},
            {d:66, s:"교재2", k:"수상 소감에 대한 그녀의 통역 어떻게 봤어?", e:"What did you think of her interpretation of his acceptance speech?"},
            {d:66, s:"교재2", k:"정말 대단하더라. 전문 통역사라고 해도 믿을 거야.", e:"I was blown away. I think she could pass for a professional interpreter."},
            {d:66, s:"교재3", k:"지난 크리스마스 때 나는 아이들을 위해 산타 역할을 하고 싶었다. 하지만 그때가 (이미) 12월 하순이라 저렴한 중고 의상밖에 구할 수가 없었다.", e:"Last Christmas, I wanted to play Santa for the kids, but it was late December, and all I could get my hands on was a cheap, used costume."},
            {d:66, s:"교재3", k:"크리스마스쯤에 는 산타 복장을 찾는 사람이 많기 때문에 아무리 늦어도 12월 초까지는 주문해야 한다.", e:"Santa costumes are in high demand around Christmas, so you should really order one by early December at the latest."},
            {d:66, s:"교재3", k:"내가 들어가자마자 아이들이 (내가) 변장한 걸 알아차리면 어쩌나 정말 걱정되었다.", e:"I was really worried that my kids would see through the disguise as soon as I walked in."},
            {d:66, s:"교재3", k:"수염은 대걸레 같아 보였고, 옷에는 심지어 진짜 단추도 없었다.", e:"The beard looked like a mop, and the suit didn’t even have real buttons."},
            {d:66, s:"교재3", k:"그래도 산타 옷을 입었고, 끝까지 (들키지 않기를 바라는) 희망을 잃지 않았다.", e:"Still, I put on the costume and hoped for the best."},
            {d:66, s:"교재3", k:"거실에 들어갔더니 아이들의 눈이 기대감으로 반짝였다.", e:"When I came into the living room, the kids’ eyes lit up with excitement."},
            {d:66, s:"교재3", k:"의상은 형편없었지만, 다행히 산타인 척 속일 수 있었고, 그날 저녁은 정말 신비로운 밤이었다.", e:"Despite the bad costume, I managed to pass for Santa, and the evening was a magical one."},

            // Day 67
            {d:67, s:"교재1", k:"내 꿈의 차인 포르쉐 911을 살 수 있는 기회를 그냥 포기할 수밖에 없었다.", e:"I had to pass up (on) getting my dream car, a Porsche 911."},
            {d:67, s:"교재1", k:"허리선이 너무 타이트해서 너무 멋진 청바지를 아쉬워하며 그냥 포기해야만 했던 적이 있나요?", e:"Have you ever had to pass up (on) a pair of jeans that looked great, only because the waist was too tight?"},
            {d:67, s:"교재1", k:"A: 왜 세 병이나 산 거야? 한 병만 있으면 되는데.", e:"A: Why did you buy three bottles? We only needed one."},
            {d:67, s:"교재1", k:"B: ‘투 플러스 원’ 행사를 하더라고. 그냥 지나칠 수가 없었어.", e:"B: It was buy two, get one free. I couldn’t pass that up."},
            {d:67, s:"교재1", k:"다이어트 중이긴 한데, 사무실에서 공짜 도넛을 주면 절대 그냥 넘어갈 수는 없지.", e:"I’m on a diet, but I can never pass up (on) free donuts at the office."},
            {d:67, s:"교재1", k:"새 옷이 필요하지는 않았지만 세일하는 걸 그냥 지나칠 수가 없었다.", e:"Even though I didn’t need a new dress, I couldn’t pass up (on) the sale."},
            {d:67, s:"교재1", k:"제가 Olivia Palermo 스타일에 푹 빠져 있어서, 그녀를 직접 만날 수 있는 기회를 그냥 보낼 수는 없었습니다.", e:"I’ve been obsessed with Olivia Palermo’s style for a while, so I couldn’t pass up (on) the chance to meet her in person!"},
            {d:67, s:"교재2", k:"안녕하세요. 우연히 이 덴마크산 의자를 봤는데요. 제가 정말 구하고 싶었던 겁니다. 표기된 가격보다 더 지불할 용의가 있습니다.", e:"Hello. I just came across this Danish chair, and it’s something I was really hoping to get my hands on. I would be willing to pay even more than the listed price."},
            {d:67, s:"교재2", k:"제안 감사합니다만, 안타깝게도 이미 다른 분에게 팔기로 해서 제안을 고사해야 할 것 같습니다.", e:"Thank you for your offer, but unfortunately, I’ll have to pass it up because I already promised to sell the chair to someone else."},
            {d:67, s:"교재2", k:"우와, 저 줄 좀 봐. 가서 무슨 일인지 한번 보자. (알고 보니 커피를 공짜로 나눠 주고 있었다.) 내가 공짜 커피는 절대로 그냥 지나치지 않지!", e:"Wow, check out that line. Let’s go over and check out what’s going on. (It turned out they were handing out free coffee.) I never pass up on free drinks!"},
            {d:67, s:"교재2", k:"친구야, 그냥 넘어가는 게 어때? 한국 속담에 이런 말이 있어. “공짜 좋아하면 대머리 된다.”", e:"Hey, dude, can’t we skip it? There is this saying in Korea. “If you go after only free things, you’ll lose your hair.”"},
            {d:67, s:"교재2", k:"너 이미 가죽 재킷 많잖아. 그냥 있는 걸로 버티지 그래?", e:"You already have enough leather jackets. Why don’t you just make do with what you already have?"},
            {d:67, s:"교재2", k:"응, 이미 많지. 근데 이 천연 가죽 재킷이 50만 원에 세일하는 걸 보니까 그냥 못 지나치겠더라고.", e:"Yeah, I know I already have enough, but when I saw this genuine leather jacket on sale for 500,000 won, I couldn’t pass it up."},
            {d:67, s:"교재3", k:"29만 킬로미터를 탄 2006년산 시에나 구매에 대한 조언이 필요합니다", e:"Need advice on buying a 2006 Sienna with 290,000 km"},
            {d:67, s:"교재3", k:"안녕하세요. 이곳은 처음입니다. 포스팅을 해도 될지는 잘 모르겠지만, 저는 믿을만한 밴을 알아보고 있는 중년 여성입니다. 차 관리에 대해서는 잘 모르고요.", e:"Hi, I’m new here. I don’t know if this is OK to post, but I’m an older woman who is trying to find a dependable van, and I don’t know much about car maintenance."},
            {d:67, s:"교재3", k:"내일 차를 보러 가기로 예약해 두었습니다. 이 차는 주행거리가 29만 킬로미터 정도 된 차입니다.", e:"I have an appointment to look at a car tomorrow with about 290,000 km on it."},
            {d:67, s:"교재3", k:"관리를 잘 한 것 같고 상태도 좋아 보입니다.", e:"It seems well-maintained, and looks fine."},
            {d:67, s:"교재3", k:"정비사가 차 상태를 확인할 예정이지만, 제가 보기에는 타이밍 벨트를 교체할 시점이 된 것 같습니다.", e:"I’m having a mechanic check it out, but from what I can tell, the timing belt probably needs replacing about now, right?"},
            {d:67, s:"교재3", k:"차주는 제가 차를 보기도 전에 가격을 530만 원에서 340만 원으로 깎아 주었습니다.", e:"The owner gave me a discount on the price from 5.3 million won to 3.4 million won before I even took a look at it."},
            {d:67, s:"교재3", k:"이 차가 내년에 수리비로 수백만 원이 들어가는 건 아닌지 궁금합니다.", e:"I just wanted to know if it’s going to end up costing me millions in maintenance over the next year."},
            {d:67, s:"교재3", k:"그럴 경우 (아쉽지만) 이번 기회를 그냥 보내야 할 것 같고요. 그래도 좋은 밴인 것 같기는 합니다.", e:"If so, I will have to pass it up, even though it looks like a nice van."},

            // Day 68
            {d:68, s:"교재1", k:"결국 제가 계산을 해 버렸어요.", e:"I ended up picking up the tab."},
            {d:68, s:"교재1", k:"뭐 좀 사다 줄까?", e:"Do you want me to pick anything up for you?"},
            {d:68, s:"교재1", k:"집에 가는 길에 저녁거리 좀 사 갈게.", e:"I’ll pick up something for dinner on my way home."},
            {d:68, s:"교재1", k:"몽골 여행 중에 우연찮게 한국에는 없는 산자나무 열매 잼을 사게 됐다.", e:"On our trip to Mongolia, we picked up sea buckthorn jam, which isn’t available back home."},
            {d:68, s:"교재1", k:"원두는 쏟으면 줍기가 (너무) 번거롭다. 튀어서 여기저기 가 버린다.", e:"Coffee beans are a hassle to pick up if you spill them. They bounce and end up going everywhere."},
            {d:68, s:"교재1", k:"내가 회사로 태우러 갈게.", e:"I will pick you up from work."},
            {d:68, s:"교재1", k:"CU에서 커피 살 건데, 너도 필요하니?", e:"I’ll pick up some coffee at the CU. Would you like some?"},
            {d:68, s:"교재1", k:"A: ‘킬로미터’를 ‘clicks’로 표현하는 분은 당신이 처음이네요.", e:"A: You’re the first person I’ve heard use the word “clicks” for “kilometers.”"},
            {d:68, s:"교재1", k:"B: 네, 회사에 캐나다 분들이 있는데 그분들 때문에 그렇게 표현하게 된 것 같아요.", e:"B: Yeah, I think I picked up that expression from the Canadians in my office."},
            {d:68, s:"교재1", k:"여러분, 어제 마친 부분부터 다시 이야기할까요?", e:"OK, guys, let’s pick up where we left off yesterday."},
            {d:68, s:"교재2", k:"그거 고수야? 으으… 내가 고수 별로 안 좋아한다고 말하지 않았나? 그나저나 어디서 산 거야? 신선한 고수를 찾기 힘들거든.", e:"Is that cilantro? Ugh… didn’t I mention that I don’t really care for cilantro? Where did you pick that up, by the way? It’s kind of hard to find fresh cilantro."},
            {d:68, s:"교재2", k:"앗, 완전 깜박했다. 숙대입구역 바로 옆에 채소 가게가 있어.", e:"Oh, dang it. That totally slipped my mind. There is this produce store right next to Sookmyung Women’s University station."},
            {d:68, s:"교재2", k:"맛있는 올리브 치즈 빵 사 왔어. 먹어 볼래? 대전에 출장 갈 때마다 성심당에서 빵을 사거든.", e:"I got you this delicious olive cheese bread. Wanna try some? Whenever I go to Daejeon for business, I always pick up some bread from Sungsimdang."},
            {d:68, s:"교재2", k:"고맙지만 괜찮아. 빵 먹으면 속이 더부룩해서. 빵은 뭔가 내 몸에 안 맞아.", e:"I’m good, thanks. I feel bloated when I have bread. There must be something about bread that just doesn’t agree with me."},
            {d:68, s:"교재2", k:"야간 근무하면서 야식하는 나쁜 습관이 생긴 것 같아.", e:"It seems like I’ve picked up a bad habit of late-night snacking from working the night shift."},
            {d:68, s:"교재2", k:"아! 그래서 지난 몇 주 동안 살이 찐 거구나. 근데 야식은 정말 몸에 안 좋아. 꼭 줄여야 해.", e:"Aha! That explains the extra pounds you’ve put on in the last few weeks. That’s totally unhealthy. You should definitely cut down."},
            {d:68, s:"교재3", k:"여보, 숙모님이 우리 아파트 잘 찾아오실지 조금 걱정이네. 이번이 서울 첫 방문이잖아.", e:"Honey, I am a bit worried that your aunt won’t be able to find her way to our apartment. This is her first visit to Seoul, after all."},
            {d:68, s:"교재3", k:"걱정 마. 내가 공항에 마중 나갈 거야. 그러면 숙모님이 지하철 타느라 헤매지 않으셔도 되니까.", e:"No worries. I’ll pick her up at the airport. That way, she doesn’t have to try and figure out the subway system."},
            {d:68, s:"교재3", k:"그럼 너무 좋지. 그런데 오늘 밤에 줌 회의 있다고 그러지 않았어?", e:"That would be so nice. But didn’t you mention that you have a Zoom meeting tonight?"},
            {d:68, s:"교재3", k:"다행히 다음 주 월요일로 미뤄졌어.", e:"That has been pushed back to next Monday, thankfully."},
            {d:68, s:"교재3", k:"너무 잘됐다! 그럼 당신이 (마중) 나간 동안 나는 마트에 들러서 장을 좀 볼게.", e:"Well, that turned out perfectly! I am going to swing by the store to pick up some groceries while you are out, then."},
            {d:68, s:"교재3", k:"좋아! 우리가 집에 도착하면 9시쯤 될 것 같아.", e:"Sounds like a plan! I think it’ll be around 9 o’clock when we get home."},

            // Day 69
            {d:69, s:"교재1", k:"그녀는 정말 눈치가 없어.", e:"She seems terrible at taking hints."},
            {d:69, s:"교재1", k:"금방 알아차리셨네요(= 눈치가 빠르시네요).", e:"You figured it out right away."},
            {d:69, s:"교재1", k:"지금은 James를 귀찮게 안 할래. 아침에 James가 굉장히 예민했던 거 눈치 못 챘니?", e:"I wouldn’t bother James right now. Didn’t you pick up on how irritable he was this morning?"},
            {d:69, s:"교재1", k:"제 남편은 제가 아무리 눈치를 줘도 못 알아차립니다.", e:"My husband never picks up on any of my hints."},
            {d:69, s:"교재1", k:"A: 밤새 뒤척였어. 한 숨도 못 잤어. (다음 날) 바쁜 날 직전이면 꼭 이래.", e:"A: I was tossing and turning all night. I couldn’t sleep at all. That always happens right before a busy day."},
            {d:69, s:"교재1", k:"B: 정말? 난 전혀 몰랐네. 저녁 식사 자리에서 힘이 넘치고 사람들과도 잘 어울리고 해서 말이야.", e:"B: Really? I didn’t pick up on that at all. You seemed energetic and were mingling with everyone at dinner tonight."},
            {d:69, s:"교재1", k:"민지는 생각보다 빠르게 언어의 뉘앙스를 알아차리더군요. 타고났어요!", e:"Minji picked up on the nuances of the language faster than expected. She’s a natural!"},
            {d:69, s:"교재1", k:"A: 다섯 살짜리 아들이 학교에서 욕을 하는 바람에 문제가 생겼어. 나한테 배운 게 확실해.", e:"A: My 5-year-old son got in trouble for swearing in school. He must’ve learned that from me."},
            {d:69, s:"교재1", k:"B: 아들 있는 데서는 말 조심해야 해. 애들은 듣는 건 전부 흡수한단 말이야.", e:"B: Be careful what you say around him. Kids pick up on everything they hear."},
            {d:69, s:"교재2", k:"그 둘 대화가 없는 것 눈치챘어? 헤어졌나 봐….", e:"Did you pick up on the lack of conversation between those two? It seems like they broke up…"},
            {d:69, s:"교재2", k:"정말 그렇게 생각해? 네가 그 말을 하니까 지난번에 Sarah랑 외출했을 때 커플 반지를 안 끼고 있었네. 야, 너 정말 이런 것에 눈치 빠르구나. 네가 말 안 했으면 난 전혀 몰랐을 거야.", e:"Do you really think so? Now that you mention it, I noticed Sarah wasn’t wearing her couple ring the last time we went out. Hey, you’re really good at picking up on stuff like that. I would have never guessed unless you said something."},
            {d:69, s:"교재2", k:"Nicholas가 오늘 아침에 기분이 안 좋아 보이더라. 어젯밤에 무슨 일 있었나 싶기도 하네.", e:"Nicholas seemed to be in a bad mood this morning. I wonder if something happened last night."},
            {d:69, s:"교재2", k:"진짜 그랬어? 난 모르겠던데. 한번 물어보지 그래?", e:"Did he really? I didn’t pick up on that. Why don’t we ask him?"},
            {d:69, s:"교재2", k:"그 술집 분위기 이상한 거 느꼈니?", e:"Did you pick up on the strange vibe in that pub?"},
            {d:69, s:"교재2", k:"그래! 아마 여자라고는 우리밖에 없어서 그런 걸 거야. 여자들은 잘 안 가는 곳이었던 것 같아. 내가 있을 곳이 아닌 느낌이었어.", e:"Yes! I think it was because we were the only girls there. I guess it was the kind of place that girls don’t usually go to. I felt like I didn’t belong there."},
            {d:69, s:"교재3", k:"제게 (영어로의) 전화 통화가 어렵다고 호소하는 한국인 학생들이 있습니다.", e:"I’ve got some Korean students who complain to me about the difficulties of talking on the phone."},
            {d:69, s:"교재3", k:"그들은 이렇게 말합니다. “영어로 전화 통화를 할 때면 상대방 말을 이해하기 어렵습니다.”", e:"They say, “I can barely understand what the other person is saying when we speak in English.”"},
            {d:69, s:"교재3", k:"이들이 왜 그런 말을 하는지 알겠어요.", e:"You know, I see where they’re coming from."},
            {d:69, s:"교재3", k:"소통이라는 것이 그저 말로 하는 표현만은 아니니까요.", e:"Communication itself isn’t just about verbal expressions."},
            {d:69, s:"교재3", k:"몸짓 언어와 표정도 중요한 부분입니다.", e:"Our body language and expressions are also a huge part."},
            {d:69, s:"교재3", k:"그래서 저는 줌 수업 시 항상 학생들에게 카메라를 켜라고 합니다.", e:"So I always encourage my students to turn on their cameras during Zoom classes."},
            {d:69, s:"교재3", k:"서로의 얼굴을 볼 수 있으면 수업 내용을 파악하기가 훨씬 더 쉬워집니다.", e:"It’s so much easier for them to pick up on what’s being communicated if we can see each other’s faces."},

            // Day 70
            {d:70, s:"교재1", k:"반창고 떼는 건 진짜 아프다. 그래서 빨리 확 떼어 버린다.", e:"Pulling off bandages can be really painful, so I choose to rip them off quickly."},
            {d:70, s:"교재1", k:"저녁을 거하게 먹고 나면 청바지 벗는 게 쉽지 않다.", e:"I have a hard time pulling my jeans off after a big dinner."},
            {d:70, s:"교재1", k:"다른 사람들은 벙거지 모자를 쓰면 멋진 것 같은데, 나는 (벙거지 스타일을) 소화하기 어렵다.", e:"I think other people look cool in bucket hats, but I can’t pull it off."},
            {d:70, s:"교재1", k:"A: 마감시간 맞추려면 24시간 이내에 책을 50페이지나 써야 해.", e:"A: I have 24 hours to write 50 pages before my book deadline."},
            {d:70, s:"교재1", k:"B: 이런. 할 수 있겠어?", e:"B: Oh my. Do you think you can pull it off?"},
            {d:70, s:"교재1", k:"(저는) 아침에 엘리베이터에 탈 때 거울로 매무새를 확인하고 셔츠에 붙은 보푸라기나 고양이 털을 떼 냅니다.", e:"When I’m taking the elevator in the morning, I check myself out in the mirror and pull off any lint or cat hair on my shirt."},
            {d:70, s:"교재1", k:"20대가 지나면 소화하기 어려운 20가지 스타일", e:"20 Looks That Are Really Hard to Pull Off Past Your Twenties"},
            {d:70, s:"교재1", k:"주연 배우가 아팠는데도 개막일 밤에 믿기 힘든 연기를 보여 주었다.", e:"The lead actor was sick, but he still pulled off an incredible performance on opening night."},
            {d:70, s:"교재2", k:"아침에 등산을 다녀왔더니 발이 부은 것 같아. 신발이 안 벗겨져.", e:"I think my feet are swollen from this morning’s hike. It’s really hard to pull off my shoes."},
            {d:70, s:"교재2", k:"응, 나도 등산 오래 하면 그럴 때가 있어. 도와줄까? 그나저나 등산은 어디로 갔던 거야?", e:"Yeah, that sometimes happens to me after a long hike. Do you need a hand? Where did you go hiking, by the way?"},
            {d:70, s:"교재2", k:"이 엄청난 틱톡 영상 좀 봐! 이 학생이 어떻게 이런 걸 할 수 있는지 믿기지 않아. 춤추는 모습이 거의 바닥 위를 떠다니네.", e:"Look at this amazing TikTok video! I can’t believe this student can even pull off something like this. The way he’s dancing, he’s basically floating over the floor."},
            {d:70, s:"교재2", k:"응. 나 그 영상 봤어. 2억 뷰를 기록했고, ‘좋아요’도 230만 개가 달렸나 보더라.", e:"Oh, yeah. I’ve seen that video. Apparently, it’s gotten over 200 million views and 2.3 million likes on TikTok."},
            {d:70, s:"교재2", k:"머리를 파란색으로 염색할까 고민 중인데, 내가 소화할 수 있을지 모르겠네. 나한테 어울릴까?", e:"I’ve been thinking about dyeing my hair blue, but I’m not sure I can pull it off. Do you think it would suit me?"},
            {d:70, s:"교재2", k:"무슨 생각을 하는 거야? 너 60대잖아. 네 나이 때 그런 말도 안 되는 색깔을 소화할 수 있는 사람은 없어.", e:"What are you thinking? You’re in your 60s. Nobody your age could pull off something that crazy."},
            {d:70, s:"교재3", k:"나는 손흥민 선수가 뛰는 토트넘의 골수 팬이다.", e:"I am a big fan of Tottenham, the team that Son Heung-min plays for."},
            {d:70, s:"교재3", k:"지난 주말에는 첼시와의 경기가 있었다.", e:"They had a match against Chelsea last weekend."},
            {d:70, s:"교재3", k:"전반에 2점 차이로 지고 있었지만, 후반에 손흥민 선수가 해트 트릭을 성공했다.", e:"In the first half they were down by two goals, but Son pulled off a hat trick in the second half."},
            {d:70, s:"교재3", k:"후반 75분까지 지고 있었는데 승리를 따냈다니 믿기지 않았다.", e:"It was unbelievable that they managed to pull off a victory when they were losing the game well into 75 minutes."},
            {d:70, s:"교재3", k:"나는 현재 (해외) 온라인 MBA 과정을 이수 중이다.", e:"I am currently working on an online MBA."},
            {d:70, s:"교재3", k:"원래는 리포트를 마쳐서 영국 시각으로 자정까지 제출해야만 했다.", e:"I was actually already supposed to have finished my paper and turned it in by midnight, British time."},
            {d:70, s:"교재3", k:"근데 시차 때문에 2시간밖에 남지 않았다는 걸 몰랐다. 그래서 제때 제출하지 못했다.", e:"But with the time difference, I didn’t realize that I had only two hours left, and I couldn’t quite pull it off in time."},
            {d:70, s:"교재3", k:"다행히 교수님께 말씀드렸더니 기한을 연장해 주셔서 벌칙 없이 리포트를 제출할 수 있었다.", e:"Thankfully, after I talked to my professor, he extended the deadline so I could submit the paper without penalty."},
            {d:70, s:"교재3", k:"운이 좋았다. 하지만 앞으로는 같은 실수를 하지 않도록 조심해야 할 것 같다.", e:"I was lucky, but I’ll have to be careful not to make the same mistake in the future."},

            // Day 71
            {d:71, s:"교재1", k:"사용하고 난 후에는 반드시 운동기구를 제자리에 두기 바랍니다. 그렇지 않으면 다른 체육관 회원들이 필요한 기구를 찾을 수가 없습니다.", e:"Please be sure to put away weights after you use them. Otherwise, other gym members can’t find what they need."},
            {d:71, s:"교재1", k:"저는 근근이 먹고살아서 공과금을 내고 나면 저축할 돈이 거의 남지 않아요.", e:"I live paycheck to paycheck. I don’t have any money left to put away after paying all my bills."},
            {d:71, s:"교재1", k:"이 먹방 유튜버는 혼자서 삼겹살 3인분을 해치우지. 그러고도 후식 먹을 배는 따로 있어.", e:"This mukbang YouTuber can put away three servings of pork belly by herself and still has room for dessert."},
            {d:71, s:"교재1", k:"제 아내는 뭐든 여기저기 두는 습관이 있어요. 절대로 제자리에 두지를 않지요.", e:"My wife has this habit of leaving everything scattered around, never putting things away."},
            {d:71, s:"교재1", k:"신형 아이패드를 사려고 그동안 돈을 모아 왔어. 그런데 그걸 보러 애플 매장에 갔더니 출시 이틀 만에 이미 다 팔렸더라.", e:"I’ve been putting away money for this new iPad, but when I went to the Apple Store to check one out, I found that they sold out just two days after launch."},
            {d:71, s:"교재1", k:"내 기억이 맞다면, 우리 삼촌은 혼자 소주 다섯 병을 마실 수 있었다.", e:"If I remember right, my uncle could put away five bottles of soju by himself."},
            {d:71, s:"교재2", k:"마르기 전에 재킷 (옷장에) 넣지 마! 그러니까 옷에 곰팡이가 피지.", e:"Don’t put away your jacket before it’s dry! That’s how you get moldy clothes."},
            {d:71, s:"교재2", k:"알았어, 알았어. 하룻밤 동안 건조대에 널어 둘게.", e:"Okay, okay. I’ll hang it up on the drying rack overnight."},
            {d:71, s:"교재2", k:"내년 여름에 유럽 여행 갈 계획이라고 들었어. 난 절대 형편이 안 돼. 여행 경비를 어떻게 마련하니?", e:"I heard you’re planning a trip to Europe next summer. I could never afford that. How can you come up with the money?"},
            {d:71, s:"교재2", k:"매달 월급에서 조금씩 떼어서 여행 자금으로 모아 왔지. 이게 쌓이면 크거든!", e:"I’ve been putting away a little from each paycheck into a travel fund. It really adds up!"},
            {d:71, s:"교재2", k:"뭘 먹어도 살이 진짜 안 쪄요. 아빠도 나랑 마찬가지잖아요. 그렇죠, 아빠?", e:"No matter what I eat, I just can’t seem to gain weight. I guess you have the same problem, right, Dad?"},
            {d:71, s:"교재2", k:"그래, 억지로라도 단백질을 충분히 섭취해야 하는데 우리는 안 그러잖아. 사촌 Robert를 봐. 닭고기랑 콩을 거의 매끼 엄청나게 먹잖아. 게다가 단백질 셰이크도 많이 먹고 말이지.", e:"Yes, but I think we’re just not forcing ourselves hard enough to eat protein. Look at your cousin Robert. He puts away a lot of chicken and beans almost every meal, and then he downs protein shakes on top of that."},
            {d:71, s:"교재3", k:"이 사무실로 이사 온 후에는 공간이 있는 곳에 되는대로 물건을 두고 있다.", e:"Ever since I moved into this place, I’ve been trying to put things away anywhere there’s space."},
            {d:71, s:"교재3", k:"사무실이 정말 엉망이 되었다.", e:"It’s become a disorganized mess."},
            {d:71, s:"교재3", k:"그래서 이번 주말에 친구 트럭을 빌릴 예정이다.", e:"That’s why I’m planning on borrowing a friend’s truck this weekend."},
            {d:71, s:"교재3", k:"저렴한 가구점에 가서는 옷장이랑 서랍을 살 것이다.", e:"I’m gonna go to that cheap furniture store and get some closets and drawers."},
            {d:71, s:"교재3", k:"교재와 수업 자료를 둘 곳이 마련되면, 이 사무실이 다양한 목적으로 더 유용하게 사용할 수 있다.", e:"Once I have proper places to put away all my textbooks and teaching materials, this place can be more useful for all kinds of purposes."},
            {d:71, s:"교재3", k:"예를 들어, 케틀 벨을 사서 오전에 여기서 운동을 할 수도 있을 것이다.", e:"Like, I could even buy some kettle bells and do workouts here in the morning."},

            // Day 72
            {d:72, s:"교재1", k:"휴대폰 내려놓고 저녁 먹어야지!", e:"Put down your phone and eat your dinner!"},
            {d:72, s:"교재1", k:"내가 볼 때 Alcon에서의 네 인턴 경력은 이력서에 기재하기에는 너무 짧아.", e:"I think your internship experience at Alcon is too short to put down on your resume."},
            {d:72, s:"교재1", k:"자전거를 대여하려면 담보로 신분증을 맡겨야 해.", e:"To rent a bike, you need to put down your ID as collateral."},
            {d:72, s:"교재1", k:"전 여자 친구랑 만날 때 항상 나를 무시한다는 느낌이 들었어. 늘 성공한 전 남자 친구와 나를 비교해서 내가 아무것도 아닌 것 같은 기분이 들게 했지.", e:"When I was dating my ex, I felt like she was always putting me down. She always compared me with her successful ex-boyfriend and made me feel like I was nothing."},
            {d:72, s:"교재1", k:"와인 잔을 너무 빨리 내려놓는 바람에 와인이 테이블에 쏟아졌다.", e:"I put down the wine glass too quickly and it spilled onto the table."},
            {d:72, s:"교재1", k:"저는 할 일이 너무 많을 때는 종이에 제 생각을 적으려고 합니다. 정리하는 데 도움이 됩니다.", e:"I try to put down my thoughts on paper when I have too many things to do. It helps me get organized."},
            {d:72, s:"교재1", k:"고객들이 차를 빌리려면 보증금으로 30만원을 예치해야 합니다.", e:"We require that our customers put down a 300,000 won security deposit to rent a car."},
            {d:72, s:"교재1", k:"그 술집에서 탭을 오픈하려면(= 나중에 술값을 한 번에 계산하려면) 카드를 맡겨야 해.", e:"If you want to open a tab at the bar, you need to put down your card."},
            {d:72, s:"교재1", k:"모든 사람들이 있는 데서 꼭 그렇게 나를 깎아내려야 했어?", e:"Why did you have to put me down in front of everybody like that?"},
            {d:72, s:"교재1", k:"저녁 식사 자리에서 아빠가 엄마가 만든 음식을 깎아내리면 마음이 안 좋다. 특히 엄마가 정말 열심히 건강식을 준비했을 때는 더 그렇다.", e:"At the dinner table, it’s disheartening when Dad puts down Mom’s cooking, especially when she’s worked hard to prepare a healthy meal."},
            {d:72, s:"교재2", k:"우리 남편은 변기 시트를 내려놓으라고 아무리 말 해도 안 돼요. 정말 짜증 나네요.", e:"My husband can’t be bothered to put the toilet seat down, which is really frustrating."},
            {d:72, s:"교재2", k:"하하. 남자들이야 맨날 그렇죠. 그쪽 남편만이 아니에요. 저희 남편도 “깜박했다”, “오늘 좀 정신이 없다”라는 등 온갖 핑계를 대면서 늘 그러거든요. 그러니까 그런 걸로 신경 쓰지 마세요.", e:"Haha. Men are always like that. It’s not just your husband. My husband is always doing that, coming up with all these different excuses, like “It just slipped my mind,” or “I’m not myself today,” so don’t let it get to you."},
            {d:72, s:"교재2", k:"이 스포츠카를 살까 싶은데, 가격이 부담스러운 게 문제야.", e:"I was thinking of getting this sports car. The thing is, I can barely afford it."},
            {d:72, s:"교재2", k:"그럼 리스하는 건 어때? 신용만 괜찮으면 선수금 없이 새 차를 리스할 수 있을지도 모르거든.", e:"Then how about just leasing it? If you have good enough credit, you might even be able to lease a new car without putting anything down."},
            {d:72, s:"교재2", k:"지원서에 긴급 연락처를 기재하지 않으셨더군요. 이유가 있을까요?", e:"I noticed you didn’t list any emergency contact on your application form. Is there a reason for that?"},
            {d:72, s:"교재2", k:"아, 누구를 기재해야 할지 결정을 못 해서요. 가족이 해외에 살거든요. 그래서 친한 친구를 추가할까 합니다. 확정하는 대로 바로 기재할게요.", e:"Oh, I’m still deciding who to put down. My family lives abroad, so I’m considering a close friend. I’ll fill it out as soon as I confirm it with them."},
            {d:72, s:"교재3", k:"지난 주말 어느 오래된 서점을 둘러보고 있다가 매력적인 이 책을 발견했는데 첫 페이지부터 매료되었다.", e:"I was checking out an old bookstore last weekend when I came across this charming book and I was hooked from the first page."},
            {d:72, s:"교재3", k:"바닥 코너 쪽에 앉아서 읽었는데, 손에서 놓을 수가 없었다.", e:"I sat in the corner on the floor, reading it, completely unable to put it down."},
            {d:72, s:"교재3", k:"몇 시간을 (책을 읽으면서) 거기에 있다가 결국 구매했다.", e:"I was there for hours, and eventually bought it."},
            {d:72, s:"교재3", k:"책이라는 것 때문에 이렇게 시간 가는 줄 모를 수 있다는 게 너무 좋다.", e:"I love how books can make me lose track of time like that."},
            {d:72, s:"교재3", k:"오늘 밤에 고등학교 때 친구들이랑 파티에 갔는데, 아내도 데려갔다.", e:"I went to a party with my high school friends tonight and brought my wife along."},
            {d:72, s:"교재3", k:"다 같이 좋은 시간을 보낼 것을 기대했다.", e:"I was hoping we’d have a good time together."},
            {d:72, s:"교재3", k:"그런데 아내가 파티 중간에 내 고등학교 때 별명 때문에 나를 놀렸다.", e:"But at one point, she made fun of me for my old high school nickname."},
            {d:72, s:"교재3", k:"내 별명은 ‘책벌레’였다. 그런데 아내는 내가 몇 년 동안 웹툰 말고는 읽은 것이 없다고 했다.", e:"I used to be called “Bookworm,” but she said I haven’t read anything besides webtoons in ages."},
            {d:72, s:"교재3", k:"나를 무시하는 느낌이었다.", e:"It felt like she was putting me down."},
            {d:72, s:"교재3", k:"그 순간은 그냥 웃어넘겼지만 정말 기분이 상했다.", e:"I laughed it off in the moment, but it actually hurt."},
            {d:72, s:"교재3", k:"그 이후로 저녁 내내 기분이 이전 같지 않았다.", e:"The rest of the evening just didn’t feel the same."},

            // Day 73
            {d:73, s:"교재1", k:"(내가) 몇 달째 미루고 있던 복잡한 세금 (신고) 서류 알지? 드디어 처리했어.", e:"You know that complicated tax paperwork I was putting off for months? I finally got around to it."},
            {d:73, s:"교재1", k:"남자 친구가 데이트 중에 자기 엄마한테 전화를 해서는 어느 카페에 가야 할지 묻더군요. 정말 정이 떨어지더라고요.", e:"He called his mom during our date to ask which cafe we should go to. It totally put me off."},
            {d:73, s:"교재1", k:"주문한 음식이 사진과 완전히 달랐는데 환불도 해주지 않아 정말 정이 떨어졌다(= 기분이 상했다).", e:"I was really put off after the dish I ordered was totally different from the photo and they wouldn’t refund me."},
            {d:73, s:"교재1", k:"이번 여름에 남미에 정말 가고 싶은데, 뉴스 보니까 최근에 위험한 모기 매개 바이러스가 유행한다고 하네. 그래서 남미 여행을 미루기로 했어.", e:"I really want to go to South America this summer, but the news is saying there’s a dangerous mosquito-borne virus going around these days, so I decided to put that trip off."},
            {d:73, s:"교재1", k:"담배 냄새가 너무 싫어서 흡연자와는 절대 사귀지 않아요.", e:"I would never date a smoker because the smell of tobacco really puts me off."},
            {d:73, s:"교재1", k:"나는 야구 광팬이다. 그런데 스타 선수들이 고액 계약을 맺을 때마다, 계약하기 전의 경기력에 미치지 못하더라. 우리 팀의 돈을 이렇게 낭비하는 걸 볼 때면 정말 야구에 대한 정이 떨어진다.", e:"I’m a big baseball fan, but I’ve noticed that whenever a star player secures a lucrative contract, his performance never lives up to his pre-contract performances. Seeing my team’s money wasted like that really puts me off."},
            {d:73, s:"교재2", k:"휴대폰으로 게임하는 거야? 너무 게으름 피우는 것 같군. 서류가 한 뭉치나 있던데, 그 일은 다 처리한 거야?", e:"You’re playing games on your phone? It looks like you’re slacking off. Did you ever get around to that work ‒ I mean, those piles of paperwork?"},
            {d:73, s:"교재2", k:"사실은 미뤄 왔던 일을 방금 다 끝냈거든. 이제 막 잠깐 쉬려고 하는 건데!", e:"I honestly did just get through all the stuff I’d been putting off. I was just starting to take a break!"},
            {d:73, s:"교재2", k:"이제 소득 신고는 다 마친 거야? 이번 주까지 해야 해. 더 미루면 안 돼.", e:"Did you file your taxes yet? This week is the deadline. You can’t put it off any longer."},
            {d:73, s:"교재2", k:"알고 있으니까 그만 좀 말해! 작년처럼 그러지 않아. 올해는 회계사한테 세금 신고 맡겼어. 이미 다 했다고!", e:"Stop trying to make me feel bad! It’s not like last year. I actually got an accountant to take care of my taxes this year. They’re already done!"},
            {d:73, s:"교재2", k:"은지가 너무 우아해서 완전 반했었거든. 그런데 욕을 하는 걸 듣고는 정이 뚝 떨어졌어.", e:"I had a big crush on Eunji in part because I thought she was classy, so when I heard her swearing, that really put me off."},
            {d:73, s:"교재2", k:"우아해 보이기는 하지. 그런데 그거 알아? 욕만 하는 게 아니야. 거의 모든 사람들에 대해서 험담을 해. 내가 너라면 은지를 멀리할 거야.", e:"She seems classy, but you know what? It’s not just her swearing. She also gossips about almost everyone. I’d stay away from her if I were you."},
            {d:73, s:"교재3", k:"앞서 말씀하신 것처럼, 분위기 반전을 위해서는 뭔가 조치가 필요합니다.", e:"As you mentioned earlier, something needs to be done to turn things around."},
            {d:73, s:"교재3", k:"석 달연속 고객이 줄고 있고, 지난달은 1월 대비 매출이 30% 감소했습니다.", e:"We’ve been losing customers for three months straight, and our sales were down 30% last month from January."},
            {d:73, s:"교재3", k:"큰 변화가 필요합니다.", e:"We’re in need of some big changes."},
            {d:73, s:"교재3", k:"신규 고객을 유입해야 하고 기존 고객층도 유지해야 합니다.", e:"We need to bring in new customers while maintaining our existing customer base."},
            {d:73, s:"교재3", k:"1층을 카페 공간으로 바꾸는 건 재미있는 생각이지만 충성 고객들을 실망시킬 수도있습니다.", e:"While turning the ground floor into a cafeteria is an interesting idea I’m afraid it may put off our loyal customers."},
            {d:73, s:"교재3", k:"어쨌든, 그 안건은 잠시 보류하고 머리를 맞대어 매출 신장을 위한 다른 방안을 고민해 봅시다.", e:"Anyway, let’s hold off on that for now and put our heads together to try to figure out other ways to boost sales."},

            // Day 74
            {d:74, s:"교재1", k:"A: 오늘 머리가 엉망이야. 밖에 나가기 싫어.", e:"A: My hair looks bad today. I don’t want to go outside."},
            {d:74, s:"교재1", k:"B: 왜 이래! 그냥 모자 쓰고 가자.", e:"B: C’mon! Just put on a hat and let’s go."},
            {d:74, s:"교재1", k:"A: 머리가 아파….", e:"A: I have a headache..."},
            {d:74, s:"교재1", k:"B: 클래식 음악 좀 틀어 줄까?", e:"B: Do you want me to put on(= turn on) some classical music?"},
            {d:74, s:"교재1", k:"A: 이봐, Dave, 운동화는 왜 신고 있는 거야?", e:"A: Hey, Dave, why do you have on your running shoes?"},
            {d:74, s:"교재1", k:"B: 퇴근하고 바로 조깅하러 가려고.", e:"B: I’m going for a jog straight after work."},
            {d:74, s:"교재1", k:"A: 여보, 왜 옷이 침대에 널브러져 있는 거야?", e:"A: Honey, why is your wardrobe laying all over the bed?"},
            {d:74, s:"교재1", k:"B: 출근 첫날 입을 옷을 여러 벌 입어 보고 있었거든.", e:"B: I was trying on different outfits for my first day at work."},
            {d:74, s:"교재1", k:"식당에 들어가기 전에 바지 입으렴. 수영복 입고 들어가면 안 돼.", e:"Put on some pants before you go in the restaurant. You can’t wear your swimsuit in there."},
            {d:74, s:"교재1", k:"아침에 향수를 뿌리다가 욕실 바닥에 병을 떨어뜨렸어요.", e:"I was putting on my perfume this morning and dropped the bottle on my bathroom floor."},
            {d:74, s:"교재1", k:"스웨터를 두 개 나 입고 있는데도 얼어 죽겠다.", e:"Even though I have two sweaters on, I am still freezing."},
            {d:74, s:"교재1", k:"양말을 안 신었네? 발이 안 추워?", e:"You don’t have any socks on? Aren’t your feet cold?"},
            {d:74, s:"교재1", k:"탈의실이 어디 있나요? 결정하기 전에 입어 보려고요.", e:"Where are the fitting rooms? I want to try this on before I decide."},
            {d:74, s:"교재1", k:"항상 먼저 입어 보고 구매하는 것이 좋습니다.", e:"It’s always a good idea to try something on before you buy it."},
            {d:74, s:"교재2", k:"Mary, 얼굴이 너무 빨개!", e:"Mary, your face is so red!"},
            {d:74, s:"교재2", k:"알아. 어제 공원에서 선크림 바르는 걸 깜박했거든.", e:"I know. I forgot to put on sunscreen at the park yesterday."},
            {d:74, s:"교재2", k:"그 재킷 입고 따뜻하겠어? 좀 얇게 보이는데.", e:"Are you going to be warm enough in that jacket? It looks pretty thin."},
            {d:74, s:"교재2", k:"응. 방한용 내의를 두 겹이나 입고 있어. 그래서 괜찮을 거야. 걱정하지 마.", e:"Yeah. I have two layers of thermal underwear on, so I’ll be fine. Don’t worry."},
            {d:74, s:"교재2", k:"이번 주말에 파란색 셔츠를 봤는데, 옷걸이에 걸려 있을 때는 엄청 좋아 보였어. 그런데 입어 보니 나랑은 안 맞더라.", e:"I saw a blue shirt this weekend that looked great on the rack, but after trying it on, it definitely wasn’t for me."},
            {d:74, s:"교재2", k:"넌 그냥 검은색이 아닌 옷을 입는 게 두려울 뿐이야. 분명 잘 어울렸을 텐데.", e:"You are just afraid to wear any clothes that aren’t black. I’m sure you looked good."},
            {d:74, s:"교재3", k:"자, 여러분, 이것은 체중을 불리고 싶은 분들에게 드리는 말씀입니다.", e:"Okay, everyone, this is for anyone hoping to gain a few pounds."},
            {d:74, s:"교재3", k:"진짜로 살을 찌우고 싶다면 칼로리가 높은 음식을 섭취하는 것이 가장 중요합니다.", e:"If you’re serious about putting on weight, the most important thing to do is eat foods that are high in calories."},
            {d:74, s:"교재3", k:"일부 단백질 셰이크는 체중을 늘리기 위한 분들에게 특화되어 있으니 이런 걸 추천합니다.", e:"Some protein shakes are specifically made for people looking to gain weight ‒ I recommend those!"},
            {d:74, s:"교재3", k:"주기적으로만 먹는다면 살찌는 데 도움이 되는 단백질 바도 있습니다.", e:"There are also some protein bars that will help you put on weight if you eat them regularly."},
            {d:74, s:"교재3", k:"매일 섭취하는 칼로리를 잘 계산하는 것도 또 다른 방법입니다.", e:"Another thing is to keep track of the calories that you are consuming each day."},
            {d:74, s:"교재3", k:"기록을 하면 원하는 만큼의 결과가 나타나지 않을 때 도움이 될 것입니다.", e:"Having a record is going to help you if you’re not seeing enough results."},
            {d:74, s:"교재3", k:"체중 증가를 위한 여러분의 여정에 행운이 있기를 바랍니다!", e:"Good luck to you guys on your weight gaining journey!"},

            // Day 75
            {d:75, s:"교재1", k:"어릴 때 엄마 꽃병을 깨뜨린 적이 있다. 엄마가 집에 오기 전에 부서진 조각을 붙이려 안간힘을 썼다.", e:"I broke my mom’s vase when I was young. I tried so hard to put together the shattered pieces before she came home."},
            {d:75, s:"교재1", k:"제 아내는 늘 냉장고에 있는 남은 음식으로 멋진 요리를 만들어냅니다.", e:"My wife always manages to put together amazing meals with leftovers in the fridge."},
            {d:75, s:"교재1", k:"자, 머리를 맞대어서 올여름 재미있는 여행 계획을 짜 보자.", e:"Let’s put our heads together and plan a fun trip this summer."},
            {d:75, s:"교재1", k:"조립 비용을 내고 싶지 않아서 새로 산 캐비닛을 직접 조립했다.", e:"I didn’t want to pay an assembly fee, so I put together my new cabinet myself."},
            {d:75, s:"교재1", k:"저는 드릴이 필요한 건 직접 조립할 수 없어요.", e:"I can’t put together anything that requires a drill."},
            {d:75, s:"교재1", k:"네가 앞부분 슬라이드 만들면 내가 마지막 부분 만들게. 그리고 이번 주말에 모두 합치자.", e:"You make the beginning slides, I’ll make the ending slides, and let’s put them all together this weekend."},
            {d:75, s:"교재1", k:"내 괴물 의상을 거의 다 완성했어. 이제 여기에 맞는 신발만 있으면 돼.", e:"I’ve almost finished putting together my monster costume. I just need some appropriate shoes."},
            {d:75, s:"교재1", k:"매년 파리를 찾는 관광객 수가 로마, 아테네, 베를린을 합친 것보다 더 많다.", e:"The number of tourists visiting Paris annually is more than those visiting Rome, Athens, and Berlin put together."},
            {d:75, s:"교재1", k:"이번 신규 스마트폰 모델의 첫 주 판매치가 이전 모델을 다 합친 것보다 더 많았다.", e:"The sales of this new smartphone model in its first week exceeded those of all previous models put together."},
            {d:75, s:"교재2", k:"내 휴대폰 스피커가 고장 났어. 고치려고 분해했는데 조립하는 방법을 모르겠어.", e:"The speaker on my phone stopped working. I took it apart to try and fix it, but now I don’t know how to put it back together."},
            {d:75, s:"교재2", k:"우와, 직접 했다고? 엄청 번거로웠을 텐데. 나라면 그냥 수리점으로 가져갔을 텐데.", e:"Wow, you tried to do it yourself? That must’ve been such a hassle. I would’ve just taken it to a repair shop."},
            {d:75, s:"교재2", k:"왔니, 수진아. 좀 피곤해 보인다. 오늘 학교에서 힘들었어?", e:"Hi, Sujin. You look tired. Tough day at school?"},
            {d:75, s:"교재2", k:"네, 선생님이 저와 Hailey를 같은 그룹 프로젝트에 넣었거든요. 누가 뭘 할 건지를 두고 또 싸웠어요. 정말 힘들었어요!", e:"Yeah, the teacher put me together with Hailey for a project, and we fought again about who should do what. It was really draining!"},
            {d:75, s:"교재2", k:"퇴근하면 늘 너무 피곤하다고 하네. 뭐 때문에 그렇게 바쁜 거야?", e:"You always say you’re exhausted after work. What’s keeping you so busy?"},
            {d:75, s:"교재2", k:"내년 예산안을 짜고 있거든. 예산안 만드는 건 원래 Jeff 일인데 육아 휴직 중이라 내가 인수인계를 받아야 했어.", e:"I’ve been putting together a budget plan for next year. It actually used to be Jeff’s job, but he’s on paternity leave, so I had to take over."},
            {d:75, s:"교재3", k:"오늘 낮에 망원동에 있는 샐러드 전문점에 점심을 먹으러 다녀왔다.", e:"I went to this salad place for lunch in Mangwon-dong this afternoon."},
            {d:75, s:"교재3", k:"내 친구 Sam이 추천해 준 곳이었다.", e:"It was actually a place my friend, Sam recommended."},
            {d:75, s:"교재3", k:"평일치고는 사람이 꽤 많아서 놀랐다.", e:"Surprisingly, it was pretty packed for a weekday."},
            {d:75, s:"교재3", k:"근데 샐러드 전문점은 처음이라 주문을 어떻게 해야 할지 몰랐다.", e:"It was my first time at a salad place, though, so I couldn’t figure out how to order."},
            {d:75, s:"교재3", k:"알고 보니 원하는 재료를 골라서 그릇에 한꺼번에 담으면 되는 거였다.", e:"It turned out you could just choose whatever ingredients you wanted and put them together in the bowl."},
            {d:75, s:"교재3", k:"원하는 것을 다 고르면 계산원이 무게를 재서 가격을 결정하게 된다.", e:"When you have everything you want, the cashier weighs it to figure out the price."},
            {d:75, s:"교재3", k:"내 학생 중에는 교수님이 있다.", e:"I have a student who is a professor."},
            {d:75, s:"교재3", k:"이 분은 반을 조별로 나눌 때 최대한 여러 인종이 한 조가 되게 하려고 한다고 했다.", e:"She told me that when she breaks up the class into small groups, she tries to make them diverse."},
            {d:75, s:"교재3", k:"미국인 학생은 미국인끼리 한 조에, 중국인 학생은 중국인끼리 또 한 조에 편성하는 걸 원하지 않는다.", e:"She doesn’t want to put all the American students together in one group and all the Chinese students together in another."},
            {d:75, s:"교재3", k:"여러 배경의 학생들을 한 조에 편성한다.", e:"She puts students from various backgrounds together in each group."}
        ];

        allData.forEach((item, index) => item.id = index + 1);
        const sourceMap = { 
            "교재1": "Model examples", 
            "교재2": "Small talk", 
            "교재3": "Cases in point", 
            "교재4": "Further studies" 
        };

        let selectedWeekMode = 'w11';
        let quizPool = [];
        let currentIndex = 0;
        let starredIds = new Set();

        function selectWeek(mode) {
            selectedWeekMode = mode;
            document.querySelectorAll('.week-tab').forEach(t => t.classList.remove('active-tab'));
            document.getElementById(`tab-${mode}`).classList.add('active-tab');
            
            const titleEl = document.getElementById('selected-week-title');
            const titles = {
                'w11': 'DAY 50-55', 'w12': 'DAY 56-60', 'w13': 'DAY 61-65',
                'w14': 'DAY 66-70', 'w15': 'DAY 71-75', 'total': 'DAY 50-75 전체'
            };
            titleEl.innerText = titles[mode];
        }

        function unlockAudio() {
            if ('speechSynthesis' in window) {
                const msg = new SpeechSynthesisUtterance("");
                window.speechSynthesis.speak(msg);
            }
        }

        function startQuiz(difficulty) {
            unlockAudio();
            let filtered = [];
            
            if (selectedWeekMode === 'total') {
                filtered = allData.filter(item => item.d >= 50 && item.d <= 75);
            } else {
                // w11: 50-55, w12: 56-60, ...
                const weekNum = parseInt(selectedWeekMode.replace('w', ''));
                if (weekNum === 11) {
                    filtered = allData.filter(item => item.d >= 50 && item.d <= 55);
                } else {
                    const startDay = (weekNum - 11) * 5 + 51;
                    const endDay = startDay + 4;
                    filtered = allData.filter(item => item.d >= startDay && item.d <= endDay);
                }
            }

            if (difficulty === 'mild') {
                // 순한맛: 교재1만 (대표예제 없음)
                filtered = filtered.filter(item => item.s === '교재1');
            } else if (difficulty === 'spicy') {
                // 매운맛: 교재 1, 2, 3 전체
                filtered = filtered.filter(item => item.s === '교재1' || item.s === '교재2' || item.s === '교재3');
            }

            if (filtered.length === 0) {
                alert("해당 범위에 데이터가 없습니다.");
                return;
            }

            quizPool = filtered.sort(() => Math.random() - 0.5).slice(0, 10);
            currentIndex = 0;
            starredIds.clear();
            
            document.getElementById('setup-screen').classList.add('hidden');
            document.getElementById('quiz-screen').classList.remove('hidden');
            showQuestion();
        }

        function showQuestion() {
            const item = quizPool[currentIndex];
            const card = document.getElementById('card-container');
            card.classList.remove('flipped');
            document.getElementById('next-btn').classList.add('hidden');
            document.getElementById('star-btn').classList.remove('star-checked');
            
            document.getElementById('q-korean').innerText = item.k;
            document.getElementById('q-english').innerText = item.e;
            document.getElementById('q-info').innerText = `Day ${item.d} - ${sourceMap[item.s]}`;
            document.getElementById('progress-text').innerText = `${currentIndex + 1} / ${quizPool.length}`;
            
            if (starredIds.has(item.id)) document.getElementById('star-btn').classList.add('star-checked');
        }

        function flipCard() {
            document.getElementById('card-container').classList.add('flipped');
            document.getElementById('next-btn').classList.remove('hidden');
        }

        function toggleStar(e) {
            e.stopPropagation();
            const item = quizPool[currentIndex];
            const starBtn = document.getElementById('star-btn');
            if (starredIds.has(item.id)) {
                starredIds.delete(item.id);
                starBtn.classList.remove('star-checked');
            } else {
                starredIds.add(item.id);
                starBtn.classList.add('star-checked');
            }
        }

        function playTTS() {
            const text = document.getElementById('q-english').innerText;
            if ('speechSynthesis' in window) {
                window.speechSynthesis.cancel();
                const msg = new SpeechSynthesisUtterance(text);
                msg.lang = 'en-US';
                msg.rate = 0.9;
                window.speechSynthesis.speak(msg);
            }
        }

        function nextQuestion() {
            currentIndex++;
            if (currentIndex < quizPool.length) showQuestion();
            else showResults();
        }

        function showResults() {
            document.getElementById('quiz-screen').classList.add('hidden');
            document.getElementById('result-screen').classList.remove('hidden');
            const listEl = document.getElementById('starred-list');
            listEl.innerHTML = '<p class="text-[10px] text-slate-400 font-black mb-4 uppercase tracking-widest text-center">⭐ 체크한 문장 다시보기</p>';
            
            const starredItems = quizPool.filter(item => starredIds.has(item.id));
            if (starredItems.length === 0) {
                listEl.innerHTML += '<p class="text-sm text-slate-400 py-12 text-center font-bold">오답이 없습니다! 완벽해요.</p>';
            } else {
                starredItems.forEach(item => {
                    const div = document.createElement('div');
                    div.className = "p-5 bg-indigo-50 rounded-2xl border border-indigo-100 mb-3";
                    div.innerHTML = `
                        <div class="flex justify-between items-start mb-2">
                            <span class="text-[9px] bg-indigo-500 text-white px-1.5 py-0.5 rounded font-black">DAY ${item.d}</span>
                            <span class="text-[9px] text-indigo-400 font-bold italic">${sourceMap[item.s]}</span>
                        </div>
                        <p class="text-xs text-slate-500 mb-1">${item.k}</p>
                        <p class="text-sm font-black text-indigo-900">${item.e}</p>
                    `;
                    listEl.appendChild(div);
                });
            }
        }
    </script>
</body>
</html>
