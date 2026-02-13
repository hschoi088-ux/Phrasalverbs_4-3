<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>구동사 스피드퀴즈 Level 2</title>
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
            <p class="text-[10px] text-slate-400 mt-1 font-bold">DAY 051 - 075</p>
        </header>

        <div class="flex space-x-2 mb-6 overflow-x-auto pb-2 no-scrollbar font-bold text-xs">
            <button onclick="selectWeek('w11')" id="tab-w11" class="week-tab flex-shrink-0 px-4 py-2 bg-white rounded-full shadow-sm border border-slate-100 active-tab">Day 51-55</button>
            <button onclick="selectWeek('w12')" id="tab-w12" class="week-tab flex-shrink-0 px-4 py-2 bg-white rounded-full shadow-sm border border-slate-100">Day 56-60</button>
            <button onclick="selectWeek('w13')" id="tab-w13" class="week-tab flex-shrink-0 px-4 py-2 bg-white rounded-full shadow-sm border border-slate-100">Day 61-65</button>
            <button onclick="selectWeek('w14')" id="tab-w14" class="week-tab flex-shrink-0 px-4 py-2 bg-white rounded-full shadow-sm border border-slate-100">Day 66-70</button>
            <button onclick="selectWeek('w15')" id="tab-w15" class="week-tab flex-shrink-0 px-4 py-2 bg-white rounded-full shadow-sm border border-slate-100">Day 71-75</button>
            <button onclick="selectWeek('total')" id="tab-total" class="week-tab flex-shrink-0 px-4 py-2 bg-white rounded-full shadow-sm border border-slate-100">전체 범위</button>
        </div>

        <div id="setup-screen" class="bg-white rounded-3xl p-8 shadow-xl border border-slate-100 text-center">
            <div id="selected-week-title" class="text-indigo-500 font-black text-xl mb-6 italic tracking-widest uppercase">DAY 51-55</div>
            <div class="space-y-4">
                <button onclick="startQuiz('mild')" class="w-full py-5 bg-emerald-500 text-white rounded-2xl font-black shadow-lg shadow-emerald-100 active:scale-95 transition">순한맛 시작</button>
                <button onclick="startQuiz('spicy')" class="w-full py-5 bg-orange-500 text-white rounded-2xl font-black shadow-lg shadow-orange-100 active:scale-95 transition">매운맛 시작</button>
            </div>
            <div class="mt-8 p-4 bg-slate-50 rounded-xl text-[11px] text-slate-400 text-left leading-relaxed">
                <p class="mb-2 text-indigo-600 font-bold underline">학습 모드 설명</p>
                <p>• <strong>순한맛</strong>: Model examples (교재1)</p>
                <p>• <strong>매운맛</strong>: 교재 1, 2, 3 전체 포함</p>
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
                        <p id="q-english" class="text-lg font-black leading-snug px-4 mb-8 text-center"></p>
                        <button onclick="event.stopPropagation(); playTTS();" class="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center active:scale-90 transition shadow-inner">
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
            // Day 51
            {d:51, s:"교재1", k:"딸아이가 실수로 풍선을 손에서 놓아 버렸고 풍선이 둥둥 떠서 하늘로 날아가자 울었어요.", e:"My daughter accidentally let go of the balloon and cried as it floated away into the sky."},
            {d:51, s:"교재1", k:"지금 만나고 있는 사람과 행복하려면 전 연인과 있었던 일을 완전히 잊어야 합니다.", e:"If you want to be happy in your current relationship, you need to let go of what happened with your exes."},
            {d:51, s:"교재1", k:"학생 수가 점점 줄어드니 우리 중 일부는 아무래도 나가야 할 것 같아.", e:"Since there are fewer and fewer students, I’m afraid some of us will have to be let go."},
            {d:51, s:"교재1", k:"잠깐 운전대에서 손을 놓아서 운전면허 시험에서 떨어졌다.", e:"I failed my driving exam after letting go of the wheel for a moment."},
            {d:51, s:"교재1", k:"나는 결국 수년간 버리지 않고 있던 오래된 책을 정리하기로 하고 책들을 도서관에 기부했다.", e:"I finally decided to let go of the old books I’d been hoarding for years and donated them to the library."},
            {d:51, s:"교재1", k:"다른 사람에 대한 안 좋은 감정은 최대한 빨리 털어 버리려고 한다. 쉽지는 않지만, 털어 버리고 나면 마음이 한결 편해진다.", e:"I try to let go of hard feelings toward others as soon as possible. It’s not easy, but I feel better once I let things go."},
            {d:51, s:"교재1", k:"A: 우리 회사가 정말 많이 힘든가 봐. / B: 응, 우리 중 일부를 내보내야 할까 봐 걱정이야.", e:"A: Seems like the company is really struggling. / B: Yeah, I'm worried that they might have to let some of us go."},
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
            {d:52, s:"교재1", k:"A: 혼자서는 몸이 안 만들어지네. 해 볼 건 다 해 봤는데. / B: 동네에서 PT 받는 거 생각해 봤어? 돈 안 아까워.", e:"A: I can’t seem to get into shape on my own. I’ve tried everything. / B: Have you looked at getting a personal trainer in your area? They’re worth every penny."},
            {d:52, s:"교재1", k:"A: 사진 동호회에 가입하는 거 생각해 봐. 기술을 키우는 데 너무 좋은 방법이거든. / B: 고마워. 꼭 고려해 볼게.", e:"A: You should consider joining the photography club; it’s a great way to improve your skills. / B: Thanks. I’ll definitely look at doing that."},
            {d:52, s:"교재1", k:"우리 새 차 사는 거 고려해 봐야 할 것 같아.", e:"Maybe we should look at buying a new car."},
            {d:52, s:"교재1", k:"다른 직장을 구하는 걸 생각해 보렴. 네 경력이면 더 많이 벌 수 있을 거야.", e:"You should look at getting another job. I know you could make more money with your experience."},
            {d:52, s:"교재1", k:"제 아들이 수학 학원에서 어려움을 겪고 있어요. 보니까 친구들이 애를 놀리는 것 같아요. / 다른 학원으로 바꿔 보는 걸 생각해 보셔야겠네요.", e:"My son’s been having trouble at his math academy. It seems like his classmates are teasing him. / You should look at switching to a different one."},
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
            {d:53, s:"교재2", k:"예전에는 뉴욕 사람들이 시골 출신을 얕잡아 보는 일이 흔했습니다. 하지만 이제 많이 나아졌습니다. 전반적으로 다양성을 중요하게 생각하지요.", e:"It used to be common for New Yorkers to look down on people from the countryside. It’s gotten better, though. We mostly appreciate diversity."},
            {d:53, s:"교재2", k:"좀 민감한 주제이긴 한데 수천 년 동안 지역 간의 경쟁 구도가 존재해 왔습니다. 이런 태도를 바꾸기란 어렵죠.", e:"It’s kind of a sensitive topic, but I’d say so, we’ve had these regional rivalries for thousands of years. It’s hard to change such attitudes."},
            {d:53, s:"교재2", k:"Charles만 그런 건 아닐 거야. 많은 신경외과 의사들이 다른 전공의들보다 자신들이 더 훌륭하다고 생각할 거야.", e:"It’s not just Charles. Lots of neurosurgeons think they’re better than other specialties."},
            {d:53, s:"교재2", k:"맞아. 그런데 응급실에 근무하는 우리의 가치를 낮게 본다는 건 믿기 힘들어. 우리가 하는 일이 정말 중요하다는 걸 알아야 해.", e:"You’re right, but I can’t believe they look down on us in emergency medicine. They must know how important our work is."},
            {d:53, s:"교재2", k:"직업적으로 잠수를 할 건 아니잖아. 중고 장비 사는 걸 너무 안 좋게 생각하지 마.", e:"You’re not going to dive professionally or anything. Don’t look down on buying used gear."},
            {d:53, s:"교재2", k:"안 돼. 완전 새것을 살 거야. 다른 사람들이 버리는 걸 사고 싶지는 않아.", e:"No way. I’d rather buy it all brand new. I don’t want stuff other people are throwing away."},
            {d:53, s:"교재3", k:"20년간 택시 기사 일을 하면서 제가 하는 일에 자긍심을 가지고 있습니다.", e:"Having worked as a cab driver for 20 years, I take pride in what I do."},
            {d:53, s:"교재3", k:"하지만 택시 기사를 좀 낮게 보는 분들이 있습니다. 우리를 특별한 기술이 없거나 전형적인 지루한 나이 든 사람들로 봅니다.", e:"However, it is true that there are some people out there who look down on cab drivers, seeing us as unskilled or stereotypical boring old guys."},
            {d:53, s:"교재3", k:"정장을 차려입고 장갑을 낍니다. 자동문이 딸린 멋진 차를 운행합니다.", e:"They dress up in suits and gloves, and they always have nice cars with automatic doors."},
            {d:53, s:"교재3", k:"도쿄 승객들은 택시 기사라는 직업을 존중하는 것 같습니다. 그들의 급여가 이를 말해 줍니다.", e:"Tokyo passengers seem to respect the job, and the pay reflects that, too."},

            // Day 54
            {d:54, s:"교재1", k:"마시고 있던 찻잔 안을 들여다보니 밑바닥에 원두가 있더라고.", e:"When I looked into the cup of tea I was drinking, I actually found a coffee bean at the bottom."},
            {d:54, s:"교재1", k:"휴대폰 속도가 느려지는 것 같으면 새 휴대폰을 장만하는 것을 진지하게 생각해 보는 게 좋을 듯해.", e:"If you think your phone is getting slow, maybe you should look into getting a new one."},
            {d:54, s:"교재1", k:"손전등을 사용해 등산로에 있는 어두운 동굴 안을 들여다보았다.", e:"I used my flashlight to look into the dark cave on the hiking trail."},
            {d:54, s:"교재1", k:"곤충 날개에 있는 비늘의 자세한 패턴을 보기 위해 현미경 안을 들여다보았다.", e:"I looked into the microscope to see the detailed patterns of scales on the insect wings."},
            {d:54, s:"교재1", k:"A: Kyle이 최근에 의기소침한 이유를 모르겠습니다. / B: 제가 한번 살펴보고 Kyle 엄마에게 전화해 보겠습니다.", e:"I’m not sure why Kyle has been feeling down. / I’ll look into it and give his mom a call."},
            {d:54, s:"교재1", k:"제가 전기차를 살까 진지하게 고민하고 있어요. 지구 온난화에 대한 죄책감이 들어서요.", e:"I’m looking into buying an electric car. I feel guilty about global warming."},
            {d:54, s:"교재2", k:"안녕하세요. 택배가 아직 도착하지 않았습니다. 오늘 아침에 도착할 거라고 했거든요.", e:"Hello. The package hasn’t been delivered yet. It said it should arrive this morning."},
            {d:54, s:"교재2", k:"불편을 드려 죄송합니다. 문제를 살펴본 후에 오늘 낮 12시 전에 연락드려도 될까요?", e:"Sorry for the inconvenience. Do you mind if we look into the matter and contact you before noon?"},
            {d:54, s:"교재2", k:"근무 시간도 줄고 해서, 밤에 영어 수업을 들을까 진지하게 고민 중이야.", e:"Now that I am working fewer hours, I have been looking into taking night English classes."},
            {d:54, s:"교재2", k:"굳이 그럴 필요는 없을 듯해. 김재우 선생님 온라인 수업이 있잖아.", e:"Don’t bother. There is no point when you have Jaewoo Kim’s online lectures."},
            {d:54, s:"교재2", k:"여보, 우리 엄마가 무릎 수술을 받으시잖아. 진우를 누구한테 봐 달라고 해야 할지 모르겠어.", e:"Honey, my mom is having knee surgery. I am not sure who should take care of Jinwoo."},
            {d:54, s:"교재2", k:"그럼 아이 돌보미를 고용하는 걸 진지하게 고민해 봐야겠다.", e:"Maybe we should look into hiring a sitter, then."},
            {d:54, s:"교재3", k:"솔직히 요즘 집에 가기가 너무 싫어. 혼자 너무 오래 살았더니 너무 외롭다.", e:"Honestly, I just hate going home. After living alone for so long, it feels so lonely."},
            {d:54, s:"교재3", k:"음, 반려견을 키워 보면 어떨까. / 나름 괜찮은 생각인 듯하네. 아파트에서 허용하는지 알아봐야겠다.", e:"Hmm, maybe you should look into getting a dog. / Not a bad idea. I’ll find out if it's allowed."},

            // Day 55
            {d:55, s:"교재1", k:"결혼식 연주곡 목록 작성을 마쳤습니다. 살짝 한번 보시고 분위기와 어울리는지 확인해 주시겠어요?", e:"I’ve just finished the playlist. Could you look it over and see if it matches the vibe?"},
            {d:55, s:"교재1", k:"제 여동생을 위해 요리할 때는 음식 재료에 기재된 영양 성분을 꼼꼼히 확인합니다.", e:"When I’m cooking for my sister, I always look carefully through the nutrition facts."},
            {d:55, s:"교재1", k:"내가 과제 한 거 훑어봐 주고 잘못된 거 있는지 확인 좀 해 줘.", e:"I need you to look over my assignment for me and check if anything is wrong."},
            {d:55, s:"교재1", k:"판매하시는 산악자전거에 관심 있습니다. 이번 주말에 제가 한번 전체적으로 볼 수 있을까요?", e:"I’m interested in the bike. Could we meet this weekend so I can look it over?"},
            {d:55, s:"교재1", k:"전화기를 팔기 전에 개인 정보가 남아 있을까 싶어서 꼼꼼하게 살펴보는 게 좋겠다고 생각했다.", e:"Before selling my phone, I decided to look through it one last time for any personal information."},
            {d:55, s:"교재1", k:"형사가 몇 시간짜리 보안 영상을 자세히 살펴보았고 강도 사건과 관련된 몇 가지 단서를 찾았다.", e:"The detective looked through hours of security footage and found some clues about the robbery."},
            {d:55, s:"교재2", k:"Jeff, 이 추천서 훑어보고 수정했으면 하는 게 있으면 알려 주세요.", e:"Jeff, feel free to look over this letter of recommendation and let me know if there’s anything to change."},
            {d:55, s:"교재2", k:"메뉴판을 다 봤는데요. 채식주의자가 먹을 만한 건 별로 안 보이네요.", e:"I’ve looked through the menu and can’t see much in the way of vegetarian meals."},
            {d:55, s:"교재2", k:"나 사실 너한테 말할 것이 있어. 남편 휴대폰을 보다가 뭘 발견했거든….", e:"Actually, I have something to share. I was looking through my husband’s phone and I found something..."},
            {d:55, s:"교재3", k:"팸플릿을 자세히 보다가 완벽한 의자를 찾았다. 딱 내가 원했던 거였다.", e:"I was looking through the pamphlet and found the perfect chair. It was exactly what I wanted."},
            {d:55, s:"교재3",3, k:"직원에게 볼 수 있냐고 물었더니, 다 판매가 되었단다!", e:"When I asked the clerk if I could see it, he told me they were sold out!"},

            // Day 56
            {d:56, s:"교재1", k:"A: 자기야, 위를 봐! / B: 우와! 별똥별이네! 소원 빌어!", e:"A: Honey, look up! / B: Wow! A shooting star! Make a wish!"},
            {d:56, s:"교재1", k:"침대에 누워 위쪽을 보면 여름이 온 것을 알 수 있습니다. 천장에 모기가 있으니까요.", e:"I know summer is here because every time I look up from my bed, there’s a mosquito on the ceiling."},
            {d:56, s:"교재1", k:"콘서트 티켓이 아직 남아 있을까? / 모르지. 한번 찾아보자.", e:"Do you think the concert still has tickets left? / I don’t know. Let’s look it up."},
            {d:56, s:"교재1", k:"드디어 희망이 보이기 시작해. 출판사에서 내 소설 관련 제안이 왔거든.", e:"Things are finally starting to look up for me. I finally got an offer on my novel."},
            {d:56, s:"교재1", k:"영화관에서 앞자리에 앉는 건 너무 싫다. 계속 올려다보고 있으면 목이 아프다.", e:"I hate sitting in the front row. Looking up the whole time makes my neck hurt."},
            {d:56, s:"교재1", k:"온라인에서 검색해 봤는데, 네이버 지도에 나오지 않았다.", e:"I looked it up online, but it didn’t come up on Naver Map."},
            {d:56, s:"교재1", k:"암호 화폐가 전망이 좋아. 투자한 것을 계속 가지고 있는 게 좋을 거야.", e:"Things are looking up for cryptocurrency. You may want to hold on to your investments."},
            {d:56, s:"교재1", k:"승진한 이후로 일이 잘 풀리고 있습니다.", e:"Things have been looking up ever since I got promoted."},
            {d:56, s:"교재2", k:"어느 순간 시계를 쳐다봤는데 5분도 안 흘렀더라고. 5시간은 지난 것 같았는데!", e:"At one point, I looked up at the clock, and not even five minutes had passed. It felt like five hours!"},
            {d:56, s:"교재2", k:"이 작가에 대해 들어 보셨어요? 인터넷에서 다른 작품을 검색해 봤는데 못 찾았어요.", e:"Have you heard of this author? I tried to look up some of his other works online, but I couldn’t find anything."},
            {d:56, s:"교재3", k:"하지만 몇 달 전에 재발했다는 얘기를 들었는데, 이번에는 상황이 낙관적이지 않다.", e:"But a few months ago, the doctors told her it had come back, and now things just aren’t looking up for her."},

            // Day 57
            {d:57, s:"교재1", k:"매듭을 풀기 위해서는 먼저 양쪽 끝을 좀 느슨하게 해야 해.", e:"In order to untie the knot, you need to loosen up both ends first."},
            {d:57, s:"교재1", k:"운동 전에는 근육을 풀어 주기 위해 스트레칭 하는 것이 중요하다.", e:"Stretching is important to loosen up your muscles before a workout."},
            {d:57, s:"교재1", k:"선생님은 아이들의 긴장을 풀어 주기 위해 농담으로 수업을 시작했다.", e:"The teacher started class with a joke to loosen everyone up."},
            {d:57, s:"교재1", k:"몇 주가 지나자, 학생들의 긴장이 풀리고 수업 시간에 말을 좀 더 많이 하기 시작했다.", e:"After a few weeks, the students started to loosen up and talk more in class."},
            {d:57, s:"교재1", k:"얽힌 머리카락을 풀려면 듬성듬성한 빗을 사용하면 돼.", e:"You can use a wide tooth comb to loosen up tight curls."},
            {d:57, s:"교재1", k:"새로운 사람들 옆에 있으면 긴장이 풀리고 편해지는 데 시간이 좀 걸려.", e:"It takes time for me to loosen up and feel comfortable around new people."},
            {d:57, s:"교재1", k:"술을 한잔하면 긴장이 풀리는 데 도움이 될 때가 있어.", e:"Sometimes having a drink can help you to loosen up."},
            {d:57, s:"교재2", k:"와인 한잔하면 긴장이 풀리고, 어울리는 데도 도움이 될 거야.", e:"Come on. A glass of wine will help you loosen up, unwind and fit in."},
            {d:57, s:"교재2", k:"벨트를 좀 풀어야만 했어. 살이 찐 기분이야.", e:"I had to loosen up my belt. I feel like I’ve gained some weight."},
            {d:57, s:"교재2", k:"넌 친구들이랑도 농담도 잘 안 하고 너무 엄격해. 가끔은 긴장을 좀 풀어야 하지 않을까?", e:"You don’t often joke around. You’re very strict. It’s okay to loosen up sometimes, right?"},
            {d:57, s:"교재3", k:"집에서 좀 더 연습하시면 다리와 등의 긴장이 풀릴 겁니다.", e:"Practice this some more at home and you’ll really loosen up your legs and back."},

            // Day 58
            {d:58, s:"교재1", k:"꿀이 떨어져서 차를 만드는 데 설탕을 쓸 수밖에 없었어요. 그런데 설탕이 더 맛있더라고요!", e:"When we ran out of honey, we had to make do with sugar. It turned out that sugar tastes better!"},
            {d:58, s:"교재1", k:"새 안경을 사고 싶었지만 가격을 보고 나니… 있는 걸로 버텨야겠어.", e:"I wanted to get new glasses, but after those prices... I guess I’ll make do with my old ones."},
            {d:58, s:"교재1", k:"컴퓨터가 안 켜지더라고요. 그래서 어쩔 수 없이 칠판으로 수업을 진행해야만 했답니다.", e:"My classroom computer would not turn on, so I had to make do with the whiteboard."},
            {d:58, s:"교재1", k:"노트북이 고장 나서 아쉬운 대로 휴대폰을 쓸 수밖에 없었다. 숙제하려니 정말 힘들었다.", e:"After my laptop broke, I had to make do with my phone. It was really hard to do schoolwork."},
            {d:58, s:"교재1", k:"아쉽지만 이 방에 만족하자. 너무 까다롭게 굴건 없잖아.", e:"Let’s just make do with this. We don’t need to be picky."},
            {d:58, s:"교재2", k:"갤럭시 신규 휴대폰이 12월이나 되어야 나올 듯하네. 그때까지는 아쉬운 대로 견뎌야 할 것 같아.", e:"The new Galaxy won’t be available until December, so I’ll have to make do with what I have."},
            {d:58, s:"교재2", k:"이 조리법대로 하려면 헤비크림이 있어야 하는데, 없네. 아쉽지만 일반 우유를 써야 할 듯해.", e:"This recipe calls for heavy cream, but we don’t have any. I guess we’ll have to make do with regular milk."},
            {d:58, s:"교재2", k:"이제 더 이상 새 옷은 안 사기로 했어. 그냥 있는 옷으로 버티려고 해.", e:"I’ve decided not to buy any more new clothing. I’ll just try to make do with what I have."},
            {d:58, s:"교재3", k:"대부분의 경우, 마음에 들지 않는 스타일에 만족할 수밖에 없었습니다. 제 사이즈 신발이 없기 때문이죠.", e:"A lot of the time, I’ve had to make do with styles I don’t love because there’s nothing else in my size."},

            // Day 59
            {d:59, s:"교재1", k:"우리 집 개가 밤새 나한테 신호를 보낸다. 무슨 말을 하려는 건지 알아들을 수 있으면 좋으련만.", e:"My dog is trying to get my attention. I wish I could make out what he’s trying to tell me."},
            {d:59, s:"교재1", k:"해마다 시력이 나빠지고 있어요. 이번에는 차트에 있는 글자가 하나도 안 보이더라고요.", e:"My vision is getting worse. This time I couldn’t make out any of the letters on the chart."},
            {d:59, s:"교재1", k:"나는 일부 영국 악센트를 알아듣기가 더 힘들다. 캐나다 친구들과 이야기할 때 가장 편하다.", e:"Some English accents are harder to make out. I’m most comfortable with my Canadian friends."},
            {d:59, s:"교재1", k:"KTX 안내방송이 나왔다. 그래서 소음 때문에 무슨 내용인지 알아들을 수가 없었다.", e:"The announcement came on, so I couldn’t make out what it said over the noise."},
            {d:59, s:"교재1", k:"가끔은 상사가 내게 원하는 게 뭔지 이해하기 어려울 때가 있어.", e:"Sometimes, I can hardly make out what my boss wants me to do."},
            {d:59, s:"교재1", k:"내 스스로의 감정을 파악하기 힘들 때가 있다. 일기를 쓰면 생각이 더 명확해진다.", e:"It’s hard to make out my own feelings sometimes. Journaling helps me better clarify my thoughts."},
            {d:59, s:"교재2", k:"죄송한데, 한 번 더 말씀해 주시겠어요? 구급차가 지나가서 못 들었어요.", e:"I’m sorry; could you repeat that? I couldn’t make it out because of the ambulance passing by."},
            {d:59, s:"교재2", k:"내 친구 휴대폰 글자가 정말 작아. 어떻게 글자를 알아보는지 모르겠어.", e:"The text on my friend’s phone is so small. I don’t know how she can make out any of the words."},
            {d:59, s:"교재2", k:"눈을 찌푸리면 뒷배경에 있는 코끼리가 보일 거야.", e:"If you squint, you can make out an elephant in the background."},
            {d:59, s:"교재3", k:"배우들이 1800년대 영어를 쓰고 있네. 원어민이지만 60%밖에 못 알아듣겠다.", e:"The actors are using 1800s English. Even as a native speaker, I can only make out about 60%."},

            // Day 60
            {d:60, s:"교재1", k:"아내가 지난주 결혼기념일을 깜박했다. 아내는 이를 만회하기 위해 나에게 PS5를 사주었다.", e:"My wife forgot our anniversary. She bought me a PlayStation 5 to make up for it."},
            {d:60, s:"교재1", k:"허비한 시간을 만회할 수는 없다. 단지 미래에 더 잘할 수 있을 뿐이다.", e:"You can’t make up for lost time. You can only do better in the future."},
            {d:60, s:"교재1", k:"밤에 아늑하게 영화를 보면서 이를 만회했습니다.", e:"I made up for it by having a cozy movie night."},
            {d:60, s:"교재1", k:"유지비 절감이 초기 비용을 상쇄하려면 5년 정도 걸리기 때문이다.", e:"It takes about five years for the savings to make up for that upfront cost."},
            {d:60, s:"교재1", k:"어제 모임에 못 가서 미안해. 브런치 때 만회할 수 있으면 좋겠다. 내가 살게.", e:"Sorry for missing our meet-up; I hope I can make up for it at brunch. It’ll be on me."},
            {d:60, s:"교재1", k:"아들 야구 경기를 놓쳤다. 경기 후에 아이스크림을 사 줌으로써 만회하려고 했다.", e:"I missed my son’s game, but I tried to make up for it by taking him out for ice cream."},
            {d:60, s:"교재1", k:"문제 청소년이었던 시절을 만회하기 위한 제 나름의 방법입니다.", e:"It’s my way of trying to make up for my years as a troubled youth."},
            {d:60, s:"교재1", k:"나 대신 회의 참석해 주면 어떻게든 내가 꼭 만회할게.", e:"If you could cover for me, I promise I’ll make up for it somehow."},
            {d:60, s:"교재2", k:"걱정 마. 오늘 저녁 사 주면 만회가 되잖아.", e:"Don’t worry. You can make up for it by buying me dinner tonight."},
            {d:60, s:"교재2", k:"전기료 절약으로 설치비 뽑는 데 최고 25년 걸린다는 계산이셨대.", e:"They calculated that it will take up to 25 years to make up for the cost in electricity bill savings."},
            {d:60, s:"교재2", k:"내년 크루즈 여행을 한다 해도 올해 휴가를 대신 할 수는 없잖아.", e:"Next year’s cruise can’t make up for this year’s vacation."},
            {d:60, s:"교재3", k:"초과 근무 수당을 받는다 해도 가족과의 시간을 놓치는 것을 만회할 수는 없어요.", e:"Getting paid more for overtime doesn’t make up for missing out on family time."},

            // Day 61
            {d:61, s:"교재1", k:"아빠가 쓰는 공구들 가지고 장난 그만 좀 쳐! 위험한 것들이 있단 말이야.", e:"Don’t mess around with your dad’s tools! Some of them are dangerous."},
            {d:61, s:"교재1", k:"음악가는 아니지만 시간이 날 때면 드럼을 가지고 노는 걸 좋아합니다.", e:"I’m not a musician, but I like to mess around with the drums when I can."},
            {d:61, s:"교재1", k:"보고서 마무리는 안 하고 휴대폰 하는 데 시간을 허비했다.", e:"I spent the whole afternoon messing around with my phone instead of finishing my report."},
            {d:61, s:"교재1", k:"미안해. 기분 상하게 할 의도는 없었어. 그냥 장난친 거라고.", e:"I’m sorry. I didn’t mean for you to take that as an insult. I was just trying to mess around."},
            {d:61, s:"교재1", k:"그 둘은 그냥 재미로 만나는 거야. 사귄다는 걸 알릴 마음이 없어.", e:"They’re just messing around; neither of them is planning on making it official."},
            {d:61, s:"교재1", k:"휴대폰 그만 만지작거려. 이제 자러 가야 할 시간이야.", e:"Stop messing around with your phone. It’s time to go to bed."},
            {d:61, s:"교재1", k:"시험공부를 해야 함에도 비디오 게임을 하면서 계속 빈둥거리네요.", e:"My son keeps messing around with video games when he should be studying."},
            {d:61, s:"교재1", k:"Andrew, 동생 좀 그만 놀리렴. 또 한 번 울리면 아빠한테 이른다.", e:"Stop messing around with your brother, Andrew. If you make him cry again, I’m telling your dad."},
            {d:61, s:"교재1", k:"이제 여러 이성을 만나는 것도 지겹습니다. 정착하고 싶네요.", e:"I am tired of messing around. I want to settle down and get married."},
            {d:61, s:"교재2", k:"끝내갈 무렵에는 슬슬 놀면서 했어.", e:"Near the end, we were pretty much just messing around."},
            {d:61, s:"교재2", k:"아니야. 그냥 농담한 거야. 귀여워.", e:"No. I was just messing around. It’s cute."},
            {d:61, s:"교재2", k:"내가 결혼을 원하지 않는다고 해서 집중을 안 하는 건 아니잖아.", e:"Just because I don’t want to get married, that doesn’t mean I’m messing around."},
            {d:61, s:"교재3", k:"출근하기가 너무 싫어서 출근 전에 30분 정도 뭉그적거리는 버릇이 있다.", e:"Honestly, before leaving for work, I tend to mess around for like 30 minutes."},

            // Day 62
            {d:62, s:"교재1", k:"공연 때 대사 몇 개를 잘못 말했지 뭐야.", e:"During the play, I messed up several of my lines."},
            {d:62, s:"교재1", k:"올림픽에서는 설사 실수를 하더라도 아무 일 없었다는 듯 행동해야 해.", e:"When you mess up in the Olympics, you’re supposed to act gracefully about it."},
            {d:62, s:"교재1", k:"프라이드치킨을 먹을 때마다 속이 뒤집어진다는 점이 문제야.", e:"My favorite food is fried chicken, but it messes up my stomach every time."},
            {d:62, s:"교재1", k:"연습하는 동안 계속 이 춤 동작을 실수하게 된다.", e:"I keep messing up this particular dance move during practice."},
            {d:62, s:"교재1", k:"내 머리 좀 만지지 마. 엉망이 될 거야. 20분이나 들여서 만졌단 말이야.", e:"Stop touching my hair. You are gonna mess it up. I spent 20 minutes getting it just right."},
            {d:62, s:"교재1", k:"그가 취소하는 바람에 제 스케줄 전체가 꼬여 버렸습니다.", e:"His cancellation has messed up my whole schedule."},
            {d:62, s:"교재1", k:"예상치 못한 일이 생겨 일상이 꼬이는 건 싫다.", e:"I don’t like when unexpected things mess up my routine."},
            {d:62, s:"교재2", k:"나 실수한 것 같아. 여자 친구에게 폰을 보여 주는데 다른 여자가 메시지를 보냈어.", e:"Nick, I think I messed up. While I was letting my girlfriend look at my phone, another girl messaged me."},
            {d:62, s:"교재2", k:"케이크를 만들어 주려 하다가, 베이킹파우더를 너무 많이 넣는 바람에 망쳤네요.", e:"I tried to make you a cake, but I messed it up by putting in too much baking powder."},
            {d:62, s:"교재2", k:"커피 안 좋아하는 게 아니고, 카페인을 섭취하면 머리가 아프거든.", e:"It’s not that I don’t like coffee. It’s just that caffeine messes me up."},
            {d:62, s:"교재3", k:"출장에서 돌아온 후 계속 수면이 엉망인 상태가 이어지고 있다.", e:"I was there for four days, but my sleep has been messed up ever since I got back."},

            // Day 63
            {d:63, s:"교재1", k:"음악 좀 바꿔 줄래? 기분이 우울해지잖아.", e:"Can you change the music? It’s messing with my mood."},
            {d:63, s:"교재1", k:"더 이상 Brandon이랑은 엮이기 싫어. 내 화를 돋워 싸움을 시작하게 한다니까.", e:"I don’t mess with Brandon anymore. He knows exactly what to say to rile me up."},
            {d:63, s:"교재1", k:"지각한 적이 너무 많아서 출근할 때 더 이상 버스는 안 탑니다.", e:"I don’t mess with the bus system anymore. It made me late too many times."},
            {d:63, s:"교재1", k:"그냥 한 말이야. 너무 예민하게 굴지 마.", e:"I was just messing with you. Don’t be so sensitive."},
            {d:63, s:"교재1", k:"이봐, 내 카메라 설정 건드린 거야? 사진이 죄다 과다 노출로 나오잖아.", e:"Hey, did you mess with the settings on my camera? All my photos are overexposed."},
            {d:63, s:"교재1", k:"늦은 시간에 커피 마시지 말아야겠어. 수면에 방해가 돼.", e:"I have to stop drinking coffee late; it messes with my sleep."},
            {d:63, s:"교재1", k:"더 이상 술은 안 마십니다. 좋을 게 하나도 없는 것 같아서요.", e:"I don’t mess with alcohol anymore. It seems like nothing good ever comes out of it."},
            {d:63, s:"교재1", k:"식중독 걸린 이후로는 여행 중에 길거리 음식은 안 먹습니다.", e:"Ever since I got food poisoning, I don’t mess with street food on my travels."},
            {d:63, s:"교재1", k:"제 친구는 일본인인 양 메뉴판을 읽지 못하는 척하면서 식당 직원을 골탕 먹입니다.", e:"My friend likes to mess with servers by pretending he’s Japanese. He’s kind of a jerk."},
            {d:63, s:"교재1", k:"내가 나가 있는 동안 누가 내 태블릿 건드린 거야? 다운 받지도 않은 앱이 있네.", e:"Who messed with my new tablet while I was gone? There’s a bunch of apps I didn’t download."},
            {d:63, s:"교재1", k:"주방에 있는 분은 건드리면 안 된다는 걸 비싼 대가를 치르고 알게 되었어요.", e:"I learned the hard way not to mess with kitchen staff."},
            {d:63, s:"교재2", k:"끊겨서 들려. 지하라서 신호가 끊기는 것 같아. 내려서 다시 전화할게.", e:"Sorry? You’re breaking up. I think being underground is messing with my signal."},
            {d:63, s:"교재2", k:"내일 만우절이라 학생들 좀 골탕 먹이려고요.", e:"I am going to mess with my students tomorrow for April Fool’s Day."},
            {d:63, s:"교재2", k:"걔는 건들지 마. 이 동네에서 제일 센 녀석들이랑 친구니까.", e:"Don’t mess with him. He’s friends with some of the strongest guys in town."},
            {d:63, s:"교재3", k:"우선 수면의 질을 떨어뜨립니다.", e:"First and foremost, alcohol really messes with your quality of sleep."},

            // Day 64
            {d:64, s:"교재1", k:"오늘 밤에 나와. 파티 안 가면 후회할 거야.", e:"Hey, come out tonight. You don’t want to miss the party."},
            {d:64, s:"교재1", k:"정말 가고 싶었는데 전날 독감에 걸렸어. / 정말 안됐다! 너무 좋은 기회를 놓쳤네!", e:"I was looking forward to it, but I got the flu. / Too bad! You really missed out!"},
            {d:64, s:"교재1", k:"걱정 마세요. 회의 때 이렇다 할 특별한 내용은 없었어요.", e:"Don’t worry. You didn’t miss out on anything in the meeting."},
            {d:64, s:"교재1", k:"파티를 즐길 수 있는 기회 혹은 상사랑 술 마실 수 있는 기회를 놓치고 싶지 않거든.", e:"I don’t want to miss out on the party or on getting to drink with the boss."},
            {d:64, s:"교재1", k:"뭐라고? 하와이 여행을 마다하는 게 말이 돼?", e:"What? Why would you want to miss out on a trip to Hawaii?"},
            {d:64, s:"교재1", k:"이건 너무 중요한 기회야! 절대로 그냥 보내지 않을 거야.", e:"This is a huge chance! I’m not going to miss out on it."},
            {d:64, s:"교재1", k:"아파서 스키 여행 갈 수 있는 기회를 놓치다니. 너무 속상해!", e:"I can’t believe I missed out on the ski trip because I was sick. What a bummer!"},
            {d:64, s:"교재2", k:"인맥을 쌓을 수 있는 기회를 놓치면 안 되니까.", e:"You don’t want to miss out on a chance to network."},
            {d:64, s:"교재2", k:"회사 회식 가는 거 싫어. 그래도 흥미로운 소소한 이야기를 놓치고 싶지 않아서 여전히 가.", e:"I don’t like company dinners, but I still go because I don’t want to miss out on the juicy small talk."},
            {d:64, s:"교재2", k:"못 오실 줄 알았더니 오셔서 다행입니다. 이번 행사를 꼭 경험하시길 바랐거든요.", e:"Well, I’m glad you could make it. I didn’t want you to miss out."},
            {d:64, s:"교재3", k:"다른 사람들은 인생을 충분히 즐기는데 나만 소외된 느낌이 든다.", e:"Seeing my friends on holiday can make me feel like I am missing out while others are living life."},

            // Day 65
            {d:65, s:"교재1", k:"저녁 먹고, 조용한 와인바로 이동해서 몇 시간 동안 이야기를 나누었어.", e:"We had dinner and moved on to a quiet wine bar where we talked for hours."},
            {d:65, s:"교재1", k:"지하철에서 우연히 전 여자 친구를 마주쳤는데도 아무렇지도 않더군요. 이제는 새출발해도 되겠구나 싶었습니다.", e:"I knew I was ready to move on when I ran into my ex and I felt completely normal."},
            {d:65, s:"교재1", k:"저는 하나의 업무를 완료하지 못하면 다음 일로 넘어가지 못하는 사람입니다.", e:"I’m the kind of person who can’t move on until I completely finish a task."},
            {d:65, s:"교재1", k:"뉴욕에 3년 살았는데 정말 좋은 경험이었습니다. 하지만 이젠 다른 도시로 갈 때가 된 것 같아요.", e:"I’ve lived in NY for three years, but now I think I am ready to move on."},
            {d:65, s:"교재1", k:"답을 모르겠으면, 다음 문제로 넘어갔다가 쉬운 것을 다 풀고 난 후에 다시 풀어 봐.", e:"When you don’t know the answer, move on and try again when you’ve finished the easier ones."},
            {d:65, s:"교재1", k:"Sarah가 이번 주말에 소개팅하기로 했어. 전 남자 친구를 굉장히 빨리 잊는 것 같아.", e:"Sarah’s going on a blind date. I guess she moves on really fast."},
            {d:65, s:"교재1", k:"스캔들 이후에 그의 팬 중 많은 이들의 마음이 이미 떠난 상태다.", e:"Following the scandal, many of his fans have already moved on."},
            {d:65, s:"교재2", k:"이제 다음으로 넘어가도 될 것 같네요. 다음 슬라이드 띄우겠습니다.", e:"I think we’re ready to move on, so I’ll just pull up the next slide."},
            {d:65, s:"교재2", k:"1차로 삼겹살 먹고 2차는 공덕역에 있는 ‘언포게터블’이라는 바에 갔어.", e:"We first went out for pork belly before moving on to a bar named “Unforgettable”."},
            {d:65, s:"교재2", k:"벌써 6개월이 지났잖아. 과거에 연연하지 말고 새출발해야지.", e:"It’s been six months already. It’s time to move on."},
            {d:65, s:"교재3", k:"이제 그녀의 전성기는 끝난 것 같다. 왜 많은 팬들이 마음이 떠나고 있는지 알겠다.", e:"It looks like her peak time is over, and I can see why many fans are moving on."},

            // Day 66
            {d:66, s:"교재1", k:"내 의상 어때? 진짜 경찰관처럼 보일까?", e:"What do you think of my costume? Could I pass for a real police officer?"},
            {d:66, s:"교재1", k:"네가 수염 기르면 아빠라고 해도 믿을 거야.", e:"If you grew a mustache, you could definitely pass for your dad."},
            {d:66, s:"교재1", k:"제가 이 조선시대 가구의 복제품을 가지고 있는데, 대부분 진짜 골동품이라고 믿을 겁니다.", e:"I have this replica. It could definitely pass for an authentic antique to most people."},
            {d:66, s:"교재1", k:"그는 정상적인 은행원이자 남편인 척 거짓 삶을 살았다. 아무도 그가 사이코패스인 줄 몰랐다.", e:"He was living his life, passing for a normal banker and husband."},
            {d:66, s:"교재1", k:"민수는 영어를 너무 잘해서 재미 교포라고 해도 믿을 것이다.", e:"Minsu’s English is so good that he can pass for a Korean-American."},
            {d:66, s:"교재1", k:"굉장히 아껴 쓴 시계라 새 제품이라고 해도 믿을 겁니다.", e:"This gently-used watch could pass for new. It’s barely been out of its box."},
            {d:66, s:"교재1", k:"파리 현지인처럼 보이고 싶거나 편안한 여행을 원한다면 알아 둬야 할 몇 가지가 있습니다.", e:"There are a few things to know if you’re trying to pass for a Paris local."},
            {d:66, s:"교재2", k:"너 영어를 너무 잘해서 원어민이라고 해도 믿겠어. 어디에서 익힌 거야?", e:"Your English is so good that you could almost pass for a native speaker. Where did you pick it up?"},
            {d:66, s:"교재2", k:"그분이 50대 후반이라는 것이 믿기지 않아. 서른이라고 해도 믿겠다.", e:"I can’t believe she is in her late 50s. She could even pass for 30."},
            {d:66, s:"교재2", k:"정말 대단하더라. 전문 통역사라고 해도 믿을 거야.", e:"I was blown away. I think she could pass for a professional interpreter."},
            {d:66, s:"교재3", k:"의상은 형편없었지만, 다행히 산타인 척 속일 수 있었고, 정말 신비로운 밤이었다.", e:"Despite the bad costume, I managed to pass for Santa, and the evening was a magical one."},

            // Day 67
            {d:67, s:"교재1", k:"내 꿈의 차인 포르쉐 911을 살 수 있는 기회를 그냥 포기할 수밖에 없었다.", e:"I had to pass up (on) getting my dream car, a Porsche 911."},
            {d:67, s:"교재1", k:"허리선이 너무 타이트해서 멋진 청바지를 아쉬워하며 그냥 포기해야만 했던 적이 있나요?", e:"Have you ever had to pass up (on) a pair of jeans only because the waist was too tight?"},
            {d:67, s:"교재1", k:"‘투 플러스 원’ 행사를 하더라고. 그냥 지나칠 수가 없었어.", e:"It was buy two, get one free. I couldn’t pass that up."},
            {d:67, s:"교재1", k:"다이어트 중이긴 한데, 사무실에서 공짜 도넛을 주면 절대 그냥 넘어갈 수는 없지.", e:"I’m on a diet, but I can never pass up (on) free donuts at the office."},
            {d:67, s:"교재1", k:"새 옷이 필요하지는 않았지만 세일하는 걸 그냥 지나칠 수가 없었다.", e:"Even though I didn’t need a new dress, I couldn’t pass up (on) the sale."},
            {d:67, s:"교재1", k:"Olivia Palermo를 직접 만날 수 있는 기회를 그냥 보낼 수는 없었습니다.", e:"I couldn’t pass up (on) the chance to meet her in person!"},
            {d:67, s:"교재2", k:"안타깝게도 이미 다른 분에게 팔기로 해서 제안을 고사해야 할 것 같습니다.", e:"Unfortunately, I’ll have to pass it up because I already promised to sell the chair to someone else."},
            {d:67, s:"교재2", k:"가서 무슨 일인지 한번 보자. 내가 공짜 커피는 절대로 그냥 지나치지 않지!", e:"Let’s go over and check out what’s going on. I never pass up on free drinks!"},
            {d:67, s:"교재2", k:"천연 가죽 재킷이 50만 원에 세일하는 걸 보니까 그냥 못 지나치겠더라고.", e:"When I saw this genuine leather jacket on sale for 500,000 won, I couldn’t pass it up."},
            {d:67, s:"교재3", k:"그럴 경우 이번 기회를 그냥 보내야 할 것 같고요. 그래도 좋은 밴인 것 같기는 합니다.", e:"If so, I will have to pass it up, even though it looks like a nice van."},

            // Day 68
            {d:68, s:"교재1", k:"결국 제가 계산을 해 버렸어요.", e:"I ended up picking up the tab."},
            {d:68, s:"교재1", k:"뭐 좀 사다 줄까? / 집에 가는 길에 저녁거리 좀 사 갈게.", e:"Do you want me to pick anything up for you? / I’ll pick up something for dinner on my way home."},
            {d:68, s:"교재1", k:"몽골 여행 중에 우연찮게 한국에는 없는 산자나무 열매 잼을 사게 됐다.", e:"On our trip to Mongolia, we picked up sea buckthorn jam."},
            {d:68, s:"교재1", k:"원두는 쏟으면 줍기가 번거롭다. 튀어서 여기저기 가 버린다.", e:"Coffee beans are a hassle to pick up if you spill them."},
            {d:68, s:"교재1", k:"내가 회사로 태우러 갈게. / CU에서 커피 살 건데, 너도 필요하니?", e:"I will pick you up from work. / I’ll pick up some coffee at the CU. Would you like some?"},
            {d:68, s:"교재1", k:"회사에 캐나다 분들이 있는데 그분들 때문에 그렇게 표현하게 된 것 같아요.", e:"I think I picked up that expression from the Canadians in my office."},
            {d:68, s:"교재1", k:"여러분, 어제 마친 부분부터 다시 이야기할까요?", e:"OK, guys, let’s pick up where we left off yesterday."},
            {d:68, s:"교재2", k:"어디서 산 거야? 신선한 고수를 찾기 힘들거든.", e:"Where did you pick that up, by the way? It’s hard to find fresh cilantro."},
            {d:68, s:"교재2", k:"성심당에서 빵을 사거든. / 고맙지만 괜찮아. 빵 먹으면 속이 더부룩해서.", e:"I always pick up some bread from Sungsimdang. / I’m good, thanks."},
            {d:68, s:"교재2", k:"야간 근무하면서 야식하는 나쁜 습관이 생긴 것 같아.", e:"It seems like I’ve picked up a bad habit of late-night snacking."},
            {d:68, s:"교재3", k:"공항에 마중 나갈 거야. 그러면 숙모님이 지하철 타느라 헤매지 않으셔도 되니까.", e:"I’ll pick her up at the airport. That way, she doesn’t have to figure out the subway."},
            {d:68, s:"교재3", k:"당신이 나간 동안 나는 마트에 들러서 장을 좀 볼게.", e:"I am going to swing by the store to pick up some groceries while you are out, then."},

            // Day 69
            {d:69, s:"교재1", k:"그녀는 정말 눈치가 없어. / 지금은 James를 귀찮게 안 할래.", e:"She seems terrible at taking hints. / I wouldn’t bother James right now."},
            {d:69, s:"교재1", k:"아침에 James가 굉장히 예민했던 거 눈치 못 챘니?", e:"Didn’t you pick up on how irritable he was this morning?"},
            {d:69, s:"교재1", k:"제 남편은 제가 아무리 눈치를 줘도 못 알아차립니다.", e:"My husband never picks up on any of my hints."},
            {d:69, s:"교재1", k:"정말? 난 전혀 몰랐네. 저녁 식사 자리에서 힘이 넘치고 했거든.", e:"Really? I didn’t pick up on that at all. You seemed energetic at dinner."},
            {d:69, s:"교재1", k:"민지는 생각보다 빠르게 언어의 뉘앙스를 알아차리더군요. 타고났어요!", e:"Minji picked up on the nuances of the language faster than expected."},
            {d:69, s:"교재1", k:"아들 있는 데서는 말 조심해야 해. 애들은 듣는 건 전부 흡수한단 말이야.", e:"Be careful what you say around him. Kids pick up on everything they hear."},
            {d:69, s:"교재2", k:"너 정말 이런 것에 눈치 빠르구나. 네가 말 안 했으면 난 전혀 몰랐을 거야.", e:"You’re really good at picking up on stuff like that. I would have never guessed."},
            {d:69, s:"교재2", k:"Nicholas가 오늘 아침에 기분이 안 좋아 보이더라. / 진짜 그랬어? 난 모르겠던데.", e:"Nicholas seemed in a bad mood. / Did he really? I didn’t pick up on that."},
            {d:69, s:"교재2", k:"그 술집 분위기 이상한 거 느꼈니? / 그래! 아마 여자라고는 우리밖에 없어서 그런 걸 거야.", e:"Did you pick up on the strange vibe? / Yes! Probably because we were the only girls."},
            {d:69, s:"교재3", k:"서로의 얼굴을 볼 수 있으면 수업 내용을 파악하기가 훨씬 더 쉬워집니다.", e:"It’s so much easier for them to pick up on what’s being communicated if we can see each other’s faces."},

            // Day 70
            {d:70, s:"교재1", k:"반창고 떼는 건 진짜 아프다. 그래서 빨리 확 떼어 버린다.", e:"Pulling off bandages can be really painful, so I choose to rip them off quickly."},
            {d:70, s:"교재1", k:"저녁을 거하게 먹고 나면 청바지 벗는 게 쉽지 않다.", e:"I have a hard time pulling my jeans off after a big dinner."},
            {d:70, s:"교재1", k:"다른 사람들은 벙거지 모자를 쓰면 멋진 것 같은데, 나는 소화하기 어렵다.", e:"I think other people look cool in bucket hats, but I can’t pull it off."},
            {d:70, s:"교재1", k:"마감시간 맞추려면 24시간 이내에 책을 50페이지나 써야 해. 할 수 있겠어?", e:"I have 24 hours to write 50 pages. Do you think you can pull it off?"},
            {d:70, s:"교재1", k:"거울로 매무새를 확인하고 셔츠에 붙은 보푸라기나 고양이 털을 떼 냅니다.", e:"I check myself out in the mirror and pull off any lint or cat hair on my shirt."},
            {d:70, s:"교재1", k:"20대가 지나면 소화하기 어려운 20가지 스타일", e:"20 Looks That Are Really Hard to Pull Off Past Your Twenties"},
            {d:70, s:"교재1", k:"주연 배우가 아팠는데도 개막일 밤에 믿기 힘든 연기를 보여 주었다.", e:"The lead actor was sick, but he still pulled off an incredible performance."},
            {d:70, s:"교재2", k:"아침에 등산을 다녀왔더니 발이 부은 것 같아. 신발이 안 벗겨져.", e:"I think my feet are swollen from the hike. It’s really hard to pull off my shoes."},
            {d:70, s:"교재2", k:"이 학생이 어떻게 이런 걸 할 수 있는지 믿기지 않아. 춤추는 모습이 거의 떠다니네.", e:"I can’t believe this student can even pull off something like this. He’s basically floating."},
            {d:70, s:"교재2", k:"머리를 파란색으로 염색할까 고민 중인데, 내가 소화할 수 있을지 모르겠네.", e:"I’ve been thinking about dyeing my hair blue, but I’m not sure I can pull it off."},
            {d:70, s:"교재3", k:"전반에 지고 있었지만, 후반에 손흥민 선수가 해트 트릭을 성공했다.", e:"In the first half they were down, but Son pulled off a hat trick in the second half."},
            {d:70, s:"교재3", k:"후반 75분까지 지고 있었는데 승리를 따냈다니 믿기지 않았다.", e:"It was unbelievable that they managed to pull off a victory."},
            {d:70, s:"교재3", k:"2시간밖에 남지 않았다는 걸 몰랐다. 그래서 제때 제출하지 못했다.", e:"I didn’t realize I had only two hours left, and I couldn’t quite pull it off in time."},

            // Day 71
            {d:71, s:"교재1", k:"반드시 운동기구를 제자리에 두기 바랍니다. 그렇지 않으면 다른 회원들이 찾을 수가 없습니다.", e:"Please be sure to put away weights after you use them. Otherwise, others can’t find them."},
            {d:71, s:"교재1", k:"저는 근근이 먹고살아서 공과금을 내고 나면 저축할 돈이 거의 남지 않아요.", e:"I live paycheck to paycheck. I don’t have any money left to put away after paying all my bills."},
            {d:71, s:"교재1", k:"이 먹방 유튜버는 혼자서 삼겹살 3인분을 해치우지. 후식 먹을 배는 따로 있어.", e:"This mukbang YouTuber can put away three servings of pork belly and still has room for dessert."},
            {d:71, s:"교재1", k:"제 아내는 뭐든 여기저기 두는 습관이 있어요. 절대로 제자리에 두지를 않지요.", e:"My wife has this habit of leaving everything scattered around, never putting things away."},
            {d:71, s:"교재1", k:"신형 아이패드를 사려고 그동안 돈을 모아 왔어. 출시 이틀 만에 이미 다 팔렸더라.", e:"I’ve been putting away money for this iPad, but I found they sold out just two days after launch."},
            {d:71, s:"교재1", k:"내 기억이 맞다면, 우리 삼촌은 혼자 소주 다섯 병을 마실 수 있었다.", e:"If I remember right, my uncle could put away five bottles of soju by himself."},
            {d:71, s:"교재2", k:"마르기 전에 재킷 넣지 마! 그러니까 옷에 곰팡이가 피지.", e:"Don’t put away your jacket before it’s dry! That’s how you get moldy clothes."},
            {d:71, s:"교재2", k:"매달 월급에서 조금씩 떼어서 여행 자금으로 모아 왔지. 이게 쌓이면 크거든!", e:"I’ve been putting away a little from each paycheck into a travel fund. It really adds up!"},
            {d:71, s:"교재2", k:"사촌 Robert를 봐. 닭고기랑 콩을 거의 매끼 엄청나게 먹잖아.", e:"Look at your cousin Robert. He puts away a lot of chicken and beans almost every meal."},
            {d:71, s:"교재3", k:"교재와 수업 자료를 둘 곳이 마련되면, 이 사무실이 더 유용하게 사용될 거야.", e:"Once I have proper places to put away all my textbooks, this place can be more useful."},

            // Day 72
            {d:72, s:"교재1", k:"휴대폰 내려놓고 저녁 먹어야지!", e:"Put down your phone and eat your dinner!"},
            {d:72, s:"교재1", k:"내가 볼 때 인턴 경력은 이력서에 기재하기에는 너무 짧아.", e:"I think your internship experience is too short to put down on your resume."},
            {d:72, s:"교재1", k:"자전거를 대여하려면 담보로 신분증을 맡겨야 해.", e:"To rent a bike, you need to put down your ID as collateral."},
            {d:72, s:"교재1", k:"전 여자 친구와 나를 비교해서 내가 아무것도 아닌 것 같은 기분이 들게 했지.", e:"She always compared me with her successful ex and made me feel like she was putting me down."},
            {d:72, s:"교재1", k:"와인 잔을 너무 빨리 내려놓는 바람에 와인이 테이블에 쏟아졌다.", e:"I put down the wine glass too quickly and it spilled onto the table."},
            {d:72, s:"교재1", k:"저는 할 일이 너무 많을 때는 종이에 제 생각을 적으려고 합니다.", e:"I try to put down my thoughts on paper when I have too many things to do."},
            {d:72, s:"교재1", k:"고객들이 차를 빌리려면 보증금으로 30만원을 예치해야 합니다.", e:"We require that our customers put down a 300,000 won security deposit to rent a car."},
            {d:72, s:"교재1", k:"그 술집에서 탭을 오픈하려면 카드를 맡겨야 해.", e:"If you want to open a tab at the bar, you need to put down your card."},
            {d:72, s:"교재1", k:"모든 사람들이 있는 데서 꼭 그렇게 나를 깎아내려야 했어?", e:"Why did you have to put me down in front of everybody like that?"},
            {d:72, s:"교재1", k:"아빠가 엄마가 만든 음식을 깎아내리면 마음이 안 좋다.", e:"It’s disheartening when Dad puts down Mom’s cooking."},
            {d:72, s:"교재2", k:"우리 남편은 변기 시트를 내려놓으라고 아무리 말 해도 안 돼요.", e:"My husband can’t be bothered to put the toilet seat down, which is really frustrating."},
            {d:72, s:"교재2", k:"신용만 괜찮으면 선수금 없이 새 차를 리스할 수 있을지도 모르거든.", e:"If you have good enough credit, you might even be able to lease a new car without putting anything down."},
            {d:72, s:"교재2", k:"지원서에 긴급 연락처를 기재하지 않으셨더군요. 아, 누구를 기재해야 할지 결정을 못 해서요.", e:"I noticed you didn’t list any emergency contact. / Oh, I’m still deciding who to put down."},
            {d:72, s:"교재3", k:"바닥 코너 쪽에 앉아서 읽었는데, 손에서 놓을 수가 없었다.", e:"I sat in the corner on the floor, reading it, completely unable to put it down."},
            {d:72, s:"교재3", k:"그런데 아내가 파티 중간에 내 고등학교 때 별명 때문에 나를 놀렸다. 나를 무시하는 느낌이었다.", e:"She made fun of me for my old nickname. It felt like she was putting me down."},

            // Day 73
            {d:73, s:"교재1", k:"몇 달째 미루고 있던 복잡한 세금 서류 알지? 드디어 처리했어.", e:"You know that complicated tax paperwork I was putting off? I finally got around to it."},
            {d:73, s:"교재1", k:"데이트 중에 자기 엄마한테 전화를 해서 카페를 묻더군요. 정말 정이 떨어지더라고요.", e:"He called his mom during our date to ask which cafe to go to. It totally put me off."},
            {d:73, s:"교재1", k:"주문한 음식이 사진과 완전히 달랐는데 환불도 해주지 않아 정말 정이 떨어졌다.", e:"I was really put off after the dish was different from the photo and they wouldn’t refund me."},
            {d:73, s:"교재1", k:"위험한 바이러스가 유행한다고 하네. 그래서 남미 여행을 미루기로 했어.", e:"There’s a dangerous virus going around, so I decided to put that trip off."},
            {d:73, s:"교재1", k:"담배 냄새가 너무 싫어서 흡연자와는 절대 사귀지 않아요.", e:"I would never date a smoker because the smell of tobacco really puts me off."},
            {d:73, s:"교재1", k:"우리 팀의 돈을 이렇게 낭비하는 걸 볼 때면 정말 야구에 대한 정이 떨어진다.", e:"Seeing my team’s money wasted like that really puts me off."},
            {d:73, s:"교재2", k:"사실은 미뤄 왔던 일을 방금 다 끝냈거든. 이제 막 잠깐 쉬려고 하는 건데!", e:"I honestly did just get through all the stuff I’d been putting off."},
            {d:73, s:"교재2", k:"이제 소득 신고는 다 마친 거야? 이번 주까지 해야 해. 더 미루면 안 돼.", e:"Did you file your taxes yet? This week is the deadline. You can’t put it off any longer."},
            {d:73, s:"교재2", k:"우아해 보이기는 하지. 그런데 그거 알아? 욕만 하는 게 아니야. 모든 사람 험담을 해. 정이 뚝 떨어졌어.", e:"She seems classy, but she gossips about almost everyone. That really put me off."},
            {d:73, s:"교재3", k:"1층을 카페로 바꾸는 건 재미있는 생각이지만 충성 고객들을 실망시킬 수도 있습니다.", e:"While turning the ground floor into a cafeteria is interesting, I’m afraid it may put off our loyal customers."},

            // Day 74
            {d:74, s:"교재1", k:"오늘 머리가 엉망이야. 밖에 나가기 싫어. / 왜 이래! 그냥 모자 쓰고 가자.", e:"My hair looks bad today. / C’mon! Just put on a hat and let’s go."},
            {d:74, s:"교재1", k:"머리가 아파…. / 클래식 음악 좀 틀어 줄까?", e:"I have a headache... / Do you want me to put on some classical music?"},
            {d:74, s:"교재1", k:"이봐, Dave, 운동화는 왜 신고 있는 거야? / 퇴근하고 바로 조깅하러 가려고.", e:"Hey Dave, why do you have on your running shoes? / I’m going for a jog after work."},
            {d:74, s:"교재1", k:"출근 첫날 입을 옷을 여러 벌 입어 보고 있었거든.", e:"I was trying on different outfits for my first day at work."},
            {d:74, s:"교재1", k:"식당에 들어가기 전에 바지 입으렴. 수영복 입고 들어가면 안 돼.", e:"Put on some pants before you go in. You can’t wear your swimsuit in there."},
            {d:74, s:"교재1", k:"아침에 향수를 뿌리다가 욕실 바닥에 병을 떨어뜨렸어요.", e:"I was putting on my perfume this morning and dropped the bottle."},
            {d:74, s:"교재1", k:"스웨터를 두 개나 입고 있는데도 얼어 죽겠다. / 양말을 안 신었네? 발 안 추워?", e:"Even though I have two sweaters on, I am freezing. / You don’t have any socks on? Aren’t your feet cold?"},
            {d:74, s:"교재1", k:"탈의실이 어디 있나요? 결정하기 전에 입어 보려고요.", e:"Where are the fitting rooms? I want to try this on before I decide."},
            {d:74, s:"교재1", k:"항상 먼저 입어 보고 구매하는 것이 좋습니다.", e:"It’s always a good idea to try something on before you buy it."},
            {d:74, s:"교재2", k:"알아. 어제 공원에서 선크림 바르는 걸 깜박했거든.", e:"I know. I forgot to put on sunscreen at the park yesterday."},
            {d:74, s:"교재2", k:"응. 방한용 내의를 두 겹이나 입고 있어. 그래서 괜찮을 거야.", e:"Yeah. I have two layers of thermal underwear on, so I’ll be fine."},
            {d:74, s:"교재2", k:"옷걸이에 걸려 있을 때는 좋아 보였어. 그런데 입어 보니 나랑은 안 맞더라.", e:"It looked great on the rack, but after trying it on, it definitely wasn’t for me."},
            {d:74, s:"교재3", k:"진짜로 살을 찌우고 싶다면 칼로리가 높은 음식을 섭취하는 것이 가장 중요합니다.", e:"If you’re serious about putting on weight, the most important thing is high-calorie foods."},
            {d:74, s:"교재3", k:"매일 섭취하는 칼로리를 잘 계산하는 것도 또 다른 방법입니다.", e:"Another thing is to keep track of the calories that you are consuming each day."},

            // Day 75
            {d:75, s:"교재1", k:"어릴 때 엄마 꽃병을 깨뜨린 적이 있다. 엄마가 오기 전에 부서진 조각을 붙이려 안간힘을 썼다.", e:"I broke my mom’s vase. I tried so hard to put together the shattered pieces before she came home."},
            {d:75, s:"교재1", k:"제 아내는 늘 냉장고에 있는 남은 음식으로 멋진 요리를 만들어냅니다.", e:"My wife always manages to put together amazing meals with leftovers in the fridge."},
            {d:75, s:"교재1", k:"자, 머리를 맞대어서 올여름 재미있는 여행 계획을 짜 보자.", e:"Let’s put our heads together and plan a fun trip this summer."},
            {d:75, s:"교재1", k:"조립 비용을 내고 싶지 않아서 새로 산 캐비닛을 직접 조립했다.", e:"I didn’t want to pay an assembly fee, so I put together my new cabinet myself."},
            {d:75, s:"교재1", k:"저는 드릴이 필요한 건 직접 조립할 수 없어요.", e:"I can’t put together anything that requires a drill."},
            {d:75, s:"교재1", k:"네가 앞부분 슬라이드 만들면 내가 마지막 부분 만들게. 그리고 모두 합치자.", e:"You make the beginning slides, I’ll make the ending slides, and let’s put them all together."},
            {d:75, s:"교재1", k:"내 괴물 의상을 거의 다 완성했어. 이제 여기에 맞는 신발만 있으면 돼.", e:"I’ve almost finished putting together my monster costume."},
            {d:75, s:"교재1", k:"매년 파리를 찾는 관광객 수가 로마, 아테네, 베를린을 합친 것보다 더 많다.", e:"The number of tourists visiting Paris is more than those visiting Rome, Athens, and Berlin put together."},
            {d:75, s:"교재1", k:"신규 스마트폰의 첫 주 판매치가 이전 모델을 다 합친 것보다 더 많았다.", e:"The sales of this new model exceeded those of all previous models put together."},
            {d:75, s:"교재2", k:"내 휴대폰 스피커가 고장 났어. 고치려고 분해했는데 조립하는 방법을 모르겠어.", e:"I took it apart to try and fix it, but now I don’t know how to put it back together."},
            {d:75, s:"교재2", k:"선생님이 저와 Hailey를 같은 그룹 프로젝트에 넣었거든요. 정말 힘들었어요!", e:"The teacher put me together with Hailey for a project, and we fought again. It was draining!"},
            {d:75, s:"교재2", k:"내년 예산안을 짜고 있거든. 육아 휴직 중이라 내가 인수인계를 받아야 했어.", e:"I’ve been putting together a budget plan for next year. I had to take over."},
            {d:75, s:"교재3", k:"알고 보니 원하는 재료를 골라서 그릇에 한꺼번에 담으면 되는 거였다.", e:"It turned out you could just choose whatever ingredients you wanted and put them together in the bowl."},
            {d:75, s:"교재3", k:"미국인 학생은 미국인끼리 편성하는 걸 원하지 않는다. 여러 배경의 학생들을 한 조에 편성한다.", e:"She doesn’t want to put all American students together. She puts students from various backgrounds together."}
        ];

        allData.forEach((item, index) => item.id = index + 1);
        const sourceMap = { 
            "교재1": "Model examples", 
            "교재2": "Small talk", 
            "교재3": "Cases in point"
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
                'w11': 'DAY 51-55', 'w12': 'DAY 56-60', 'w13': 'DAY 61-65',
                'w14': 'DAY 66-70', 'w15': 'DAY 71-75', 'total': 'DAY 51-75 전체'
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
                filtered = allData.filter(item => item.d >= 51 && item.d <= 75);
            } else {
                const startDay = (parseInt(selectedWeekMode.replace('w', '')) - 1) * 5 + 1;
                const endDay = startDay + 4;
                filtered = allData.filter(item => item.d >= startDay && item.d <= endDay);
            }

            if (difficulty === 'mild') {
                // 순한맛: 교재1(Model examples)만
                filtered = filtered.filter(item => item.s === '교재1');
            } else {
                // 매운맛: 전체 (교재1, 2, 3)
                filtered = filtered; 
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
