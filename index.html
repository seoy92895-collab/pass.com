<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <title>PASS신분증</title>
  <style>
    :root {
      --bg: #f4f5f8;
      --card: #ffffff;
      --text: #16181d;
      --muted: #5b616e;
      --line: #e5e8ef;
      --primary: #2554e6;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Noto Sans KR", sans-serif;
    }

    html, body {
      width: 100%;
      height: 100%;
      background: var(--bg);
      overflow-x: hidden;
    }

    .app {
      width: 100%;
      min-height: 100dvh;
      background: var(--bg);
      display: flex;
      flex-direction: column;
      padding-top: env(safe-area-inset-top);
      padding-bottom: env(safe-area-inset-bottom);
    }

    .screen {
      display: none;
      flex-direction: column;
      flex: 1;
    }

    .screen.active {
      display: flex;
    }

    /* 상단 헤더 */
    .topbar {
      background: #ffffff;
      padding: 10px 16px 0;
      border-bottom: 1px solid var(--line);
      position: sticky;
      top: 0;
      z-index: 10;
    }

    .topbar-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 44px;
    }

    .icon-btn {
      background: none;
      border: none;
      font-size: 20px;
      color: var(--text);
      cursor: pointer;
      padding: 6px;
      border-radius: 8px;
    }

    .topbar-title {
      font-size: 17px;
      font-weight: 700;
      color: var(--text);
    }

    .topbar-actions {
      display: flex;
      gap: 4px;
    }

    .tabs {
      display: flex;
      gap: 18px;
      margin-top: 6px;
    }

    .tab {
      background: none;
      border: none;
      padding: 10px 2px;
      font-size: 15px;
      font-weight: 600;
      color: var(--muted);
      cursor: pointer;
      position: relative;
      display: flex;
      align-items: center;
      gap: 4px;
    }

    .tab .badge {
      font-size: 10px;
      line-height: 1.15;
      padding: 2px 5px;
      border-radius: 4px;
      background: #eef0f4;
      color: #5b6170;
      font-weight: 600;
    }

    .tab.active {
      color: var(--text);
    }

    .tab.active::after {
      content: "";
      position: absolute;
      left: 0;
      right: 0;
      bottom: 0;
      height: 2.5px;
      background: var(--text);
      border-radius: 2px;
    }

    /* 메인 카드 영역 */
    .main-content {
      padding: 14px 16px 24px;
      flex: 1;
      display: flex;
      flex-direction: column;
    }

    .id-card {
      position: relative;
      border-radius: 18px;
      overflow: hidden;
      box-shadow: 0 8px 26px rgba(20, 28, 56, 0.08);
      border: 1px solid var(--line);
      background:
        radial-gradient(circle at 22% 52%, rgba(255, 255, 255, 0.85) 0%, rgba(244, 232, 222, 0.65) 36%, rgba(235, 224, 214, 0.92) 72%),
        repeating-radial-gradient(circle at 68% 45%, rgba(182, 160, 136, 0.16) 0px, rgba(182, 160, 136, 0.16) 2px, transparent 2px, transparent 8px),
        #efe6dc;
    }

    /* 상단 계속 흐르는 문구 배너 */
    .marquee-banner {
      background: linear-gradient(90deg, #5876f5, #7690ff);
      color: #ffffff;
      height: 30px;
      overflow: hidden;
      display: flex;
      align-items: center;
      white-space: nowrap;
      font-size: 12.5px;
      font-weight: 700;
    }

    .marquee-track {
      display: inline-flex;
      animation: marqueeLoop 14s linear infinite;
    }

    .marquee-track span {
      padding-right: 48px;
    }

    @keyframes marqueeLoop {
      0% { transform: translateX(0); }
      100% { transform: translateX(-50%); }
    }

    /* 사진 영역 */
    .photo-area {
      position: relative;
      padding: 18px 20px 10px;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .photo-frame {
      width: 176px;
      height: 214px;
      border-radius: 6px;
      background: #f5f0e2;
      border: 1px solid rgba(150, 135, 115, 0.35);
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.06);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      position: relative;
    }

    .photo-frame img,
    .photo-frame video {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .photo-placeholder {
      text-align: center;
      color: #5b554c;
      font-size: 13px;
      line-height: 1.5;
      padding: 12px;
    }

    .photo-change-badge {
      position: absolute;
      bottom: 6px;
      right: 6px;
      background: rgba(22, 24, 29, 0.65);
      color: #fff;
      font-size: 11px;
      padding: 3px 7px;
      border-radius: 999px;
    }

    .live-timestamp {
      position: absolute;
      right: 12px;
      bottom: 14px;
      writing-mode: vertical-rl;
      font-size: 11px;
      color: rgba(35, 35, 35, 0.72);
      letter-spacing: 0.5px;
    }

    /* 상세 텍스트 영역 */
    .detail-body {
      padding: 8px 22px 20px;
    }

    .service-caption {
      font-size: 13px;
      color: #4b505c;
      margin-bottom: 4px;
    }

    .tap-edit {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      border-radius: 6px;
      padding: 2px 5px;
      margin-left: -5px;
      cursor: pointer;
    }

    .tap-edit:active,
    .tap-edit:hover {
      background: rgba(37, 84, 230, 0.12);
    }

    .name-text {
      font-size: 27px;
      font-weight: 800;
      color: var(--text);
      letter-spacing: -0.3px;
    }

    .rrn-row {
      margin-top: 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .rrn-group {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 4px;
      font-size: 18px;
      font-weight: 700;
      color: var(--text);
    }

    .inline-edit-input {
      font-size: 17px;
      font-weight: 700;
      color: var(--text);
      background: #ffffff;
      border: 1.5px solid var(--primary);
      border-radius: 7px;
      padding: 3px 7px;
      outline: none;
    }

    .inline-edit-input.name-in {
      font-size: 22px;
      width: 160px;
    }

    .inline-edit-input.front-in {
      width: 86px;
    }

    .inline-edit-input.back-in {
      width: 136px;
    }

    /* 토글 스위치 */
    .switch {
      position: relative;
      display: inline-block;
      width: 52px;
      height: 30px;
      flex-shrink: 0;
    }

    .switch input {
      opacity: 0;
      width: 0;
      height: 0;
    }

    .slider {
      position: absolute;
      inset: 0;
      background-color: #cbd2e1;
      border-radius: 999px;
      transition: 0.2s;
      cursor: pointer;
    }

    .slider::before {
      content: "";
      position: absolute;
      height: 24px;
      width: 24px;
      left: 3px;
      bottom: 3px;
      background-color: #ffffff;
      border-radius: 50%;
      transition: 0.2s;
      box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
    }

    .switch input:checked + .slider {
      background-color: var(--primary);
    }

    .switch input:checked + .slider::before {
      transform: translateX(22px);
    }

    .addr-line,
    .sub-addr-line {
      margin-top: 8px;
      font-size: 14.5px;
      font-weight: 600;
      color: #262930;
    }

    .bottom-meta {
      margin-top: 22px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .legal-btn {
      background: none;
      border: none;
      font-size: 13px;
      color: #4b505c;
      cursor: pointer;
    }

    .issued-date {
      font-size: 15px;
      font-weight: 700;
      color: var(--text);
    }

    .card-footer-btn {
      width: 100%;
      border: none;
      background: rgba(235, 240, 250, 0.92);
      color: var(--text);
      font-size: 15.5px;
      font-weight: 700;
      padding: 16px;
      cursor: pointer;
      border-top: 1px solid rgba(0, 0, 0, 0.05);
    }

    /* 설정 화면 */
    .form-wrap {
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      background: #fff;
      margin: 14px;
      border-radius: 18px;
      border: 1px solid var(--line);
    }

    .form-section-title {
      font-size: 16px;
      font-weight: 800;
      color: var(--text);
    }

    .field-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .field.full {
      grid-column: 1 / -1;
    }

    .field label {
      font-size: 13px;
      font-weight: 600;
      color: var(--muted);
    }

    .field input {
      background: #f3f5f8;
      border: 1px solid #e2e6ee;
      border-radius: 10px;
      padding: 12px 14px;
      font-size: 15px;
      color: var(--text);
    }

    .file-row {
      display: flex;
      align-items: center;
      gap: 10px;
      background: #f3f5f8;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid #e2e6ee;
    }

    .file-btn {
      background: #e2e6ee;
      border: none;
      padding: 7px 12px;
      border-radius: 8px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
    }

    .file-name {
      font-size: 13px;
      color: var(--muted);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .save-btn {
      margin-top: 6px;
      background: var(--primary);
      color: #fff;
      border: none;
      border-radius: 12px;
      padding: 14px;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
    }

    .modal-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.45);
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 50;
    }

    .modal-backdrop.open { display: flex; }

    .modal-card {
      background: #fff;
      max-width: 350px;
      width: 100%;
      border-radius: 16px;
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .modal-card button {
      align-self: flex-end;
      background: var(--primary);
      color: #fff;
      border: none;
      padding: 8px 16px;
      border-radius: 8px;
      font-weight: 600;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div class="app">
    <section id="mainScreen" class="screen active">
      <header class="topbar">
        <div class="topbar-row">
          <button class="icon-btn" onclick="alert('첫 화면입니다.')">&lt;</button>
          <div class="topbar-title">PASS신분증</div>
          <div class="topbar-actions">
            <button class="icon-btn" title="사진 변경" onclick="triggerPhotoPick()">⛶</button>
            <button class="icon-btn" title="설정" onclick="openScreen('settingsScreen')">⚙</button>
          </div>
        </div>
        <nav class="tabs" id="tabBar">
          <button class="tab active" data-tab="주민등록증">주민등록 <span class="badge">확인<br/>서비스</span></button>
          <button class="tab" data-tab="운전면허증">운전면허 <span class="badge">확인<br/>서비스</span></button>
          <button class="tab" data-tab="스마트티켓">스마트티켓</button>
        </nav>
      </header>

      <div class="main-content">
        <article class="id-card">
          <div class="marquee-banner">
            <div class="marquee-track">
              <span>주민등록증 이미지 위변조 및 부정 사용 금지 (위반시 3년 이하의 징역 또는 3천만원 이하의 벌금)</span>
              <span>주민등록증 이미지 위변조 및 부정 사용 금지 (위반시 3년 이하의 징역 또는 3천만원 이하의 벌금)</span>
            </div>
          </div>

          <div class="photo-area">
            <div class="photo-frame" id="photoFrame" onclick="triggerPhotoPick()" title="클릭하여 사진 변경">
              <div class="photo-placeholder" id="photoPlaceholder">
                <div style="font-size:34px;">☺</div>
                <div>사진을 눌러 변경</div>
              </div>
              <span class="photo-change-badge">사진변경</span>
            </div>
            <div class="live-timestamp" id="liveTimestamp">2026.12.12 11:45:00</div>
          </div>

          <div class="detail-body">
            <div class="service-caption" id="cardSubtitle">주민등록증 모바일 확인서비스</div>

            <div id="nameSlot">
              <span class="tap-edit name-text" onclick="editInline('name')" title="눌러서 이름 수정">
                <span id="displayName">둘리</span>
              </span>
            </div>

            <div class="rrn-row">
              <div class="rrn-group">
                <span id="frontSlot">
                  <span class="tap-edit" onclick="editInline('front')" title="눌러서 앞자리 수정">
                    <span id="displayFront">070101</span>
                  </span>
                </span>
                <span>-</span>
                <span id="backSlot">
                  <span class="tap-edit" onclick="editInline('back')" title="눌러서 뒷자리 수정">
                    <span id="displayBack">주민번호 뒷자리</span>
                  </span>
                </span>
              </div>

              <label class="switch" title="뒷자리 표시 토글">
                <input type="checkbox" id="revealToggle" checked onchange="renderAll()" />
                <span class="slider"></span>
              </label>
            </div>

            <div class="addr-line" id="displayRegion">서울특별시</div>
            <div class="sub-addr-line" id="displayAddress">상세주소</div>

            <div class="bottom-meta">
              <button class="legal-btn" onclick="openLegalModal()">법적 효력 안내 &gt;</button>
              <span class="issued-date" id="displayIssuedDate">2025.03.12</span>
            </div>
          </div>

          <button class="card-footer-btn" onclick="openQrInfoModal()">QR정보 표시</button>
        </article>
      </div>
    </section>

    <section id="settingsScreen" class="screen">
      <header class="topbar">
        <div class="topbar-row">
          <button class="icon-btn" onclick="openScreen('mainScreen')">&lt;</button>
          <div class="topbar-title">설정</div>
          <div style="width:32px;"></div>
        </div>
      </header>

      <form class="form-wrap" id="settingsForm">
        <div class="form-section-title">신분증 표시 정보 (예시용)</div>

        <div class="field full">
          <label for="inName">이름</label>
          <input id="inName" type="text" value="둘리" />
        </div>

        <div class="field-grid">
          <div class="field">
            <label for="inFront">생년월일 (앞 6자리)</label>
            <input id="inFront" type="text" maxlength="6" value="070101" />
          </div>
          <div class="field">
            <label for="inBack">뒷자리 표기</label>
            <input id="inBack" type="text" maxlength="12" value="주민번호 뒷자리" />
          </div>
        </div>

        <div class="field full">
          <label for="inRegion">시/도</label>
          <input id="inRegion" type="text" value="서울특별시" />
        </div>

        <div class="field full">
          <label for="inAddress">상세주소</label>
          <input id="inAddress" type="text" value="상세주소" />
        </div>

        <div class="field full">
          <label for="inIssuedDate">발급일</label>
          <input id="inIssuedDate" type="text" value="2025.03.12" />
        </div>

        <div class="field full">
          <label>신분증 사진 (이미지 또는 짧은 영상)</label>
          <div class="file-row">
            <button type="button" class="file-btn" onclick="triggerPhotoPick()">파일 선택</button>
            <span class="file-name" id="fileNameLabel">선택한 파일 없음</span>
            <input id="inMedia" type="file" accept="image/*,video/mp4,video/quicktime" hidden />
          </div>
        </div>

        <button type="submit" class="save-btn">저장하고 돌아가기</button>
      </form>
    </section>
  </div>

  <div class="modal-backdrop" id="infoModal">
    <div class="modal-card">
      <h3 id="modalTitle">법적 효력 안내</h3>
      <p id="modalDesc" style="font-size:13.5px; color:#4b5563; line-height:1.6;"></p>
      <button onclick="closeModal()">확인</button>
    </div>
  </div>

  <script>
    const STORAGE_KEY = "pass_detail_ui_demo_v3";
    const defaultData = {
      name: "둘리",
      front: "070101",
      back: "주민번호 뒷자리",
      region: "서울특별시",
      address: "상세주소",
      issuedDate: "2025.03.12",
      photoDataUrl: ""
    };

    let state = loadData();

    function loadData() {
      try {
        const raw = JSON.parse(localStorage.getItem(STORAGE_KEY));
        return { ...defaultData, ...(raw || {}) };
      } catch {
        return { ...defaultData };
      }
    }

    function saveData() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch {}
    }

    function renderAll() {
      const reveal = document.getElementById("revealToggle").checked;
      document.getElementById("displayName").textContent = state.name;
      document.getElementById("displayFront").textContent = state.front;
      document.getElementById("displayBack").textContent = reveal ? state.back : "•••••••";
      document.getElementById("displayRegion").textContent = state.region;
      document.getElementById("displayAddress").textContent = state.address;
      document.getElementById("displayIssuedDate").textContent = state.issuedDate;

      document.getElementById("inName").value = state.name;
      document.getElementById("inFront").value = state.front;
      document.getElementById("inBack").value = state.back;
      document.getElementById("inRegion").value = state.region;
      document.getElementById("inAddress").value = state.address;
      document.getElementById("inIssuedDate").value = state.issuedDate;

      if (state.photoDataUrl) {
        applyPhotoUrl(state.photoDataUrl, false);
      }
    }

    function editInline(key) {
      const slotMap = {
        name: { el: "nameSlot", cls: "inline-edit-input name-in", max: 20, fallback: "둘리" },
        front: { el: "frontSlot", cls: "inline-edit-input front-in", max: 6, fallback: "070101" },
        back: { el: "backSlot", cls: "inline-edit-input back-in", max: 12, fallback: "주민번호 뒷자리" }
      };
      const cfg = slotMap[key];
      const slot = document.getElementById(cfg.el);

      const input = document.createElement("input");
      input.type = "text";
      input.value = state[key];
      input.className = cfg.cls;
      input.maxLength = cfg.max;

      const finish = () => {
        const val = input.value.trim();
        state[key] = val || cfg.fallback;
        saveData();
        restoreSlot(key);
        renderAll();
      };

      input.addEventListener("blur", finish);
      input.addEventListener("keydown", e => {
        if (e.key === "Enter") {
          e.preventDefault();
          input.blur();
        } else if (e.key === "Escape") {
          restoreSlot(key);
          renderAll();
        }
      });

      slot.innerHTML = "";
      slot.appendChild(input);
      input.focus();
      input.select();
    }

    function restoreSlot(key) {
      if (key === "name") {
        document.getElementById("nameSlot").innerHTML = `
          <span class="tap-edit name-text" onclick="editInline('name')">
            <span id="displayName">${state.name}</span>
          </span>`;
      } else if (key === "front") {
        document.getElementById("frontSlot").innerHTML = `
          <span class="tap-edit" onclick="editInline('front')">
            <span id="displayFront">${state.front}</span>
          </span>`;
      } else {
        document.getElementById("backSlot").innerHTML = `
          <span class="tap-edit" onclick="editInline('back')">
            <span id="displayBack">${state.back}</span>
          </span>`;
      }
    }

    function triggerPhotoPick() {
      document.getElementById("inMedia").click();
    }

    function applyPhotoUrl(url, isVideo) {
      const frame = document.getElementById("photoFrame");
      frame.querySelectorAll("img, video, #photoPlaceholder").forEach(el => el.remove());

      if (isVideo) {
        const vid = document.createElement("video");
        vid.src = url;
        vid.autoplay = true;
        vid.loop = true;
        vid.muted = true;
        vid.playsInline = true;
        frame.prepend(vid);
      } else {
        const img = document.createElement("img");
        img.src = url;
        img.alt = "프로필 사진";
        frame.prepend(img);
      }
    }

    document.getElementById("inMedia").addEventListener("change", e => {
      const file = e.target.files[0];
      if (!file) return;
      document.getElementById("fileNameLabel").textContent = file.name;

      if (file.type.startsWith("video/")) {
        const objUrl = URL.createObjectURL(file);
        applyPhotoUrl(objUrl, true);
      } else {
        const reader = new FileReader();
        reader.onload = () => {
          state.photoDataUrl = reader.result;
          saveData();
          applyPhotoUrl(reader.result, false);
        };
        reader.readAsDataURL(file);
      }
    });

    function openScreen(id) {
      renderAll();
      document.querySelectorAll(".screen").forEach(s => s.classList.remove("active"));
      document.getElementById(id).classList.add("active");
    }

    function openLegalModal() {
      document.getElementById("modalTitle").textContent = "법적 효력 안내";
      document.getElementById("modalDesc").textContent =
        "이 화면은 UI 레이아웃과 인터랙션 동작을 확인하기 위한 연습용 데모 페이지입니다. 실제 신분 확인이나 법적 효력은 없습니다.";
      document.getElementById("infoModal").classList.add("open");
    }

    function openQrInfoModal() {
      document.getElementById("modalTitle").textContent = "QR정보 표시";
      document.getElementById("modalDesc").textContent =
        "데모 화면에서는 상세정보 뷰만 표시됩니다.";
      document.getElementById("infoModal").classList.add("open");
    }

    function closeModal() {
      document.getElementById("infoModal").classList.remove("open");
    }

    document.getElementById("settingsForm").addEventListener("submit", e => {
      e.preventDefault();
      state.name = document.getElementById("inName").value.trim() || "둘리";
      state.front = document.getElementById("inFront").value.trim() || "070101";
      state.back = document.getElementById("inBack").value.trim() || "주민번호 뒷자리";
      state.region = document.getElementById("inRegion").value.trim() || "서울특별시";
      state.address = document.getElementById("inAddress").value.trim() || "상세주소";
      state.issuedDate = document.getElementById("inIssuedDate").value.trim() || "2025.03.12";
      saveData();
      renderAll();
      openScreen("mainScreen");
    });

    document.querySelectorAll("#tabBar .tab").forEach(tab => {
      tab.addEventListener("click", () => {
        document.querySelectorAll("#tabBar .tab").forEach(t => t.classList.remove("active"));
        tab.classList.add("active");
        const name = tab.dataset.tab;
        document.getElementById("cardSubtitle").textContent =
          name === "스마트티켓" ? "모바일 스마트티켓 확인서비스" : `${name} 모바일 확인서비스`;
      });
    });

    function formatNow(d) {
      const pad = n => String(n).padStart(2, "0");
      return `${d.getFullYear()}.${pad(d.getMonth() + 1)}.${pad(d.getDate())} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;
    }

    setInterval(() => {
      document.getElementById("liveTimestamp").textContent = formatNow(new Date());
    }, 1000);

    renderAll();
    document.getElementById("liveTimestamp").textContent = formatNow(new Date());
  </script>
</body>
</html>
