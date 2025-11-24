<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>ระบบนับแต้มเกมส์ NINGONG</title>
  <!-- Font Awesome -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <!-- ฟอนต์แนวเกมส์ Orbitron -->
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@700;800&display=swap" rel="stylesheet">
  <style>
    *{box-sizing:border-box;font-family:'Segoe UI',Tahoma,Geneva,Verdana,sans-serif}
    body{background:linear-gradient(135deg,#6a11cb 0%,#2575fc 100%);margin:0;padding:20px;min-height:100vh;color:#333}
    .container{max-width:1400px;margin:0 auto;background:#fff;padding:25px;border-radius:15px;box-shadow:0 10px 30px rgba(0,0,0,.2);position:relative}
    
    /* หัวข้อ NINGONG - ปรับปรุงใหม่ตามที่ร้องขอ */
    .title {
        font-family: 'Orbitron', sans-serif;
        font-size: 75px;
        font-weight: 800;
        text-align: center;
        letter-spacing: 7px;
        margin-top: 20px;
        margin-bottom: 20px;
        position: relative;

        /* พื้นควันแดง–ดำ–ขาว */
        background:
            radial-gradient(circle at 20% 30%, rgba(0,0,0,1), transparent 40%),
            radial-gradient(circle at 80% 70%, rgba(255,0,0,1), transparent 40%),
            radial-gradient(circle at 50% 50%, rgba(255,255,255,1), transparent 55%);
        background-size: 200% 200%;
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;

        /* ควันลอย */
        animation: smokeFlow 8s ease-in-out infinite;

        /* เงานุ่ม ๆ เล็กน้อย */
        filter: drop-shadow(0 0 6px rgba(255,0,0,0.15));
    }

    /* เอฟเฟกต์ควันเคลื่อน */
    @keyframes smokeFlow {
        0%   { background-position:  0% 50%; }
        50%  { background-position:100% 50%; }
        100% { background-position: 0% 50%; }
    }

    .header-row{display:flex;align-items:center;justify-content:space-between;gap:12px;margin:0}
    .header-datetime{color:#bdbdbd;font-weight:600;letter-spacing:.3px;white-space:nowrap;cursor:pointer;transition:all 0.3s ease}
    .header-datetime:hover{color:#3498db;transform:translateY(-1px)}

    .setup-header{display:block;margin-bottom:8px}
    .count-row{display:flex;align-items:center;justify-content:space-between;gap:12px;margin:12px 0 10px}
    .player-count{font-weight:600;color:#2c3e50}

    .quick-add{display:flex;align-items:center;gap:10px;flex-wrap:wrap;margin:8px 0 14px}
    .quick-add-label{font-weight:600;color:#2c3e50}
    .chips{display:flex;gap:8px;flex-wrap:wrap}
    .chip{background:#eef3ff;color:#1f4bb0;border:none;border-radius:999px;padding:8px 12px;font-weight:700;cursor:pointer}
    .chip:hover{transform:translateY(-1px);box-shadow:0 2px 6px rgba(0,0,0,.12)}

    /* ป้อนชื่อผู้เล่น - ปรับปรุงใหม่ */
    .player-input{display:flex;align-items:center;gap:10px;margin-bottom:10px}
    .input-wrapper{position:relative;flex:1}
    .input-name{
      padding:12px 85px 12px 18px;
      font-size:16px;
      border-radius:999px;
      border:2px solid #ccc;
      outline:none;
      width:100%;
      font-weight:bold;
      transition:0.2s;
      text-transform:uppercase;
      color:#1f4bb0; /* สีน้ำเงินเหมือนปุ่มเลือกผู้เล่น */
      box-sizing:border-box;
    }
    .input-name::placeholder {
      color:#aaa; /* สีจางสำหรับ placeholder */
    }
    .input-name:focus{border-color:#3498db}
    .input-error{border-color:#e74c3c !important}
    
    /* ปุ่มลบใหญ่ขึ้น + ขอบสมดุล - ปรับเอฟเฟกต์ให้เหมือนปุ่มอื่น */
    .clear-btn{
      position:absolute;
      right:10px;
      top:50%;
      transform:translateY(-50%);
      border:none;
      background:#e63946;
      color:white;
      font-size:16px;
      cursor:pointer;
      padding:8px 16px;
      line-height:1;
      border-radius:50px; /* ทรงแคปซูลเหมือนปุ่มอื่น */
      display:none;
      font-weight:bold;
      box-shadow:0 2px 5px rgba(0,0,0,.1);
      transition:all .25s;
    }
    .clear-btn:hover{
      transform:translateY(-50%) translateY(-2px);
      box-shadow:0 4px 8px rgba(0,0,0,.15);
      background:#c0392b;
    }
    .clear-btn:active{
      transform:translateY(-50%);
    }

    /* ปรับปุ่มทั้งหมดให้เป็นทรงแคปซูล */
    button {
      color:#fff;
      border:none;
      padding:12px 18px;
      cursor:pointer;
      font-size:16px;
      font-weight:600;
      transition:all .25s;
      box-shadow:0 2px 5px rgba(0,0,0,.1);
      border-radius: 50px !important; /* ทรงแคปซูล */
    }
    button:hover{transform:translateY(-2px);box-shadow:0 4px 8px rgba(0,0,0,.15)}
    button:active{transform:translateY(0)}
    button:disabled{background:#95a5a6;cursor:not-allowed;transform:none;box-shadow:none}
    
    .add-top-btn{background:#3498db;white-space:nowrap}
    .start-btn{background:#95a5a6;display:block;width:33.333%;margin:20px auto 0 auto;padding:14px 26px;font-size:18px}
    .start-btn.enabled{background:#2ecc71}
    .start-btn.enabled:hover{background:#27ae60}

    /* ปุ่มเพิ่มรอบ */
    #new-round-btn{background:#3498db !important}
    #new-round-btn:hover{background:#2980b9 !important}

    .page{display:none;animation:fadeIn .5s.ease}
    .active{display:block}

    .timer-row{position:sticky;top:0;z-index:50;display:flex;justify-content:space-between;align-items:center;gap:10px;padding-top:10px;background:#fff;position:relative}
    .timer-status{display:none;background:none;color:#eee;padding:8px 10px;border-radius:8px;font-weight:700;}
    
    /* นาฬิกาจับเวลา */
    .timer-container{
      background:#2c3e50;
      color:#fff;
      padding:10px 20px;
      border-radius:50px;
      font-size:1.05rem;
      font-weight:700;
      box-shadow:0 4px 8px rgba(0,0,0,.2);
      user-select:none;
      transition: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
      min-width: 140px;
      text-align: center;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      overflow: hidden;
      /* เพิ่มการรักษาขนาดเพื่อไม่ให้ขยับองค์ประกอบอื่น */
      flex-shrink: 0;
      height: 50px;
    }

    /* สไตล์เมื่อกล่องนาฬิกาแปลงร่างเป็นป้ายรอบ */
    .timer-container.round-badge {
      background: #e74c3c;
      color: #fff;
      font-size: 1.3rem;
      font-weight: 800;
      padding: 10px 20px;
      animation: badgeAppear 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
      min-width: 140px;
      width: auto;
      /* รักษาขนาดเดิมเพื่อไม่ให้ขยับองค์ประกอบอื่น */
      height: 50px;
    }

    /* เอฟเฟกต์การแสดงป้ายรอบใหม่ */
    @keyframes badgeAppear {
      0% { 
        transform: scale(0.9); 
        opacity: 0; 
      }
      50% {
        transform: scale(1.05);
      }
      100% { 
        transform: scale(1); 
        opacity: 1; 
      }
    }

    .table-container{
      overflow:auto;
      max-height:70vh;
      margin-top:14px;
      position:relative;
      background:#fff;
    }

    table{
      width:100%;
      border-collapse:separate;
      border-spacing:0;
      margin-top:10px;
    }

    th,td{
      border:1px solid #ddd;
      padding:14px;
      text-align:center;
      min-width:100px;
      background:#fff;
    }

    thead th{
      position:sticky;
      top:0;
      z-index:10;
      background:#2c3e50;
      color:#fff;
      box-shadow:0 2px 5px rgba(0,0,0,.08);
    }

    .round-header{
      position:sticky;
      left:0;
      z-index:11;
      background:#34495e !important;
      color:#fff;
      cursor:pointer;
      font-weight:600;
    }

    .round-col{min-width:85px;width:85px}

    tbody tr:hover td:not(.round-header){background:#f1f8ff}

    .score-cell{cursor:pointer;transition:transform .15s,box-shadow .15s;font-weight:500;position:relative;min-height:50px}
    .score-cell.used{background:#fff}
    .score-cell.zero{color:#d32f2f;font-weight:700}
    .score-cell.max-score{color:#1976d2;font-weight:700}
    .score-cell.zero-streak{background:#ffe3e3 !important}
    .score-cell.max-streak{background:#e3f0ff !important}

    /* ป้ายผู้เล่น - ปรับปรุงใหม่ตามที่ร้องขอ */
    .player-header{
      position:relative;
      padding-top: 25px !important; /* เพิ่มพื้นที่ด้านบนสำหรับป้าย */
    }
    
    .player-notice{
      position:absolute;
      top: 6px; /* เว้นระยะจากขอบบน */
      right: 6px; /* เว้นระยะจากขอบขวา */
      border-radius:50%;
      width:22px;
      height:22px;
      font-size:11px;
      font-weight:700;
      display:flex;
      align-items:center;
      justify-content:center;
      box-shadow:0 1px 3px rgba(0,0,0,.3);
      z-index:12; /* ให้สูงกว่า th */
      pointer-events: none;
    }
    
    /* สีป้ายแบบใหม่ตามอันดับ */
    .badge-gold{
      background:linear-gradient(135deg,#FFD700 0%,#FFA000 100%);
      color:#fff7e6;
      border:1px solid #FFA000;
    }
    .badge-silver{
      background:linear-gradient(135deg,#C0C0C0 0%,#8C8C8C 100%);
      color:#f3f4f6;
      border:1px solid #8C8C8C;
    }
    .badge-bronze{
      background:linear-gradient(135deg,#CD7F32 0%,#B87333 100%);
      color:#fff7e6;
      border:1px solid #B87333;
    }
    .badge-none{
      background:transparent !important;
      border:none !important;
      color:transparent !important;
    }
    
    /* สีป้ายสำหรับช่วงที่ 2 (Sequence) - ปรับปรุงใหม่ตามเงื่อนไขใหม่ */
    .player-notice.sequence-normal {
        background: #cccccc !important; /* พื้นหลังเทา */
        color: #ffffff  !important; /* ตัวเลขขาว */
        text-shadow: none !important;
        border: 1px solid #999999 !important;
    }

    .player-notice.sequence-latest {
        background: #ff4444 !important; /* พื้นหลังแดง */
        color: #ffffff !important; /* ตัวเลขขาว */
        text-shadow: none !important;
        border: 1px solid #cc0000 !important;
    }

    .player-notice.sequence-max {
        background: #cccccc !important; /* พื้นหลังเทา */
        color: #000000 !important; /* ตัวเลขดำ */
        text-shadow: none !important;
        border: 0.5px solid #000000 !important; /* กรอบดำ */
        box-shadow: 0 0 10px rgba(255, 255, 255, 0.8); /* ไฟนีออนขาว */
    }

    .player-notice.sequence-max-normal {
        background: #cccccc !important; /* พื้นหลังเทา */
        color: #000000 !important; /* ตัวเลขดำ */
        text-shadow: none !important;
        border: 0.5px solid #000000 !important; /* กรอบดำ */
        box-shadow: 0 0 10px rgba(255, 255, 255, 0.8); /* ไฟนีออนขาว */
    }

    .player-notice.sequence-max-latest {
        background: #ff4444 !important; /* พื้นหลังแดง */
        color: #000000 !important; /* ตัวเลขดำ */
        border: 0.5px solid #000000 !important; /* กรอบดำ */
        box-shadow: 0 0 10px rgba(255, 255, 255, 0.8); /* ไฟนีออนขาว */
    }

    .player-notice.empty{
      background:transparent !important;
      border:none !important;
      color:transparent !important;
    }

    .score-cell.disabled{cursor:not-allowed;opacity:.6;background-color:#f9f9f9 !important}

    tfoot tr.summary td{background:#ecf0f1;color:#555;font-weight:600}
    tfoot tr.summary td.round-header{background:#ecf0f1 !important;color:#2c3e50}
    tfoot tr.summary-total{position:sticky;bottom:0;z-index:9}
    tfoot tr.summary-max, tfoot tr.summary-zero{position:static}
    tfoot tr.summary-max td, tfoot tr.summary-zero td{background:#f7f7f7}
    tfoot tr.summary-max td.round-header, tfoot tr.summary-zero td.round-header{background:#f7f7f7 !important}
    
    .total-max-cell{background:#e3f0ff !important;color:#1976d2;font-weight:800}
    .total-min-cell{background:#ffe3e3 !important;color:#d32f2f;font-weight:800}
    
    .max-count-cell{color:#cbdaf2!important;font-weight:800}
    .zero-count-cell{color:#e5cccc!important;font-weight:800}

    .controls-row{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-top:20px;flex-wrap:nowrap;overflow-x:auto;-webkit-overflow-scrolling:touch;white-space:nowrap}
    .controls-left{display:flex;align-items:center;gap:8px;flex:0 0 auto}
    .controls-right{display:flex;align-items:center;gap:10px;flex:0 0 auto}

    /* ปุ่มรีเซ็ต - ปรับสีตามที่ร้องขอ */
    .reset-btn{
      background:#95a5a6 !important;
      border-radius: 50% !important; /* ทำให้เป็นวงกลม */
      width: 50px;
      height: 50px;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 0 !important;
    }
    .reset-btn:hover{background:#7f8c8d !important}
    .reset-btn.completed{
      background:#FF9800 !important; /* สีส้ม */
    }
    .reset-btn.completed:hover{background:#F57C00 !important}

    /* ============================== */
    /* NINGONG Panel - แก้ไขตามที่ร้องขอ */
    /* ============================== */
    .ningong-panel{
      display:flex;
      align-items:center;
      gap: 8px;
      background:transparent;
      font-family:'Orbitron', sans-serif;
      padding: 0 !important;
    }
    .ningong-title{
      margin:0;
      color:#2c3e50;
      font-size:1rem;
      font-weight:800;
      font-family:'Orbitron', sans-serif;
      white-space: nowrap;
      text-shadow: 0 1.5px 2px rgba(0,0,0,0.35);
    }
    .ningong-fields{
      display:flex;
      align-items:center;
      gap: 8px;
    }
    .ningong-input{
      background:transparent;
      border:none;
      outline:none;
      text-align:left;
      font-weight:800;
      color:#2c3e50;
      font-family:'Orbitron', sans-serif;
      padding: 8px 2px !important;
      margin:0 !important;
      border-radius: 0;
      font-size: 16px;
      height: 40px;
      box-sizing: border-box;
      text-shadow: 0 1.5px 2px rgba(0,0,0,0.35);
    }

    /* ช่องตัวเลข - ปรับขนาดตามที่ร้องขอ */
    .ningong-input[type="text"]:first-of-type {
      width: 30px !important; /* เพียงพอสำหรับตัวเลข 2 หลัก */
      font-size: 16px;
      text-align:center;

    }

    /* ช่องตัวอักษร - ปรับขนาดตามที่ร้องขอ */
    .ningong-input[type="text"]:last-of-type {
      width: 180px !important; /* พอดีกับชื่อผู้เล่นสูงสุด 6 คน */
      font-size: 16px;
    }

    .danger{background:#e74c3c !important}
    .danger:hover{background:#c0392b !important}

    /* ปุ่มบันทึกเป็นรูปภาพ - เปลี่ยนเป็นสีเทา */
    .save-btn{background:#95a5a6 !important}
    .save-btn.completed{background:#9b59b6 !important}
    .save-btn:hover{background:#7f8c8d !important}
    .save-btn.completed:hover{background:#8e44ad !important}

    .chip.used{background:#e0e0e0 !important;color:#9e9e9e !important;cursor:default;pointer-events:none;box-shadow:none;transform:none}

    /* ============================== */
    /* เอฟเฟกต์ FX36 – Fire Glow สำหรับหัวคอลัมน์ */
    /* ============================== */
    .fire-glow-effect {
        animation: firePulse 2s ease-in-out infinite alternate;
        position: relative;
        z-index: 12;
    }

    @keyframes firePulse {
        0% {
            text-shadow: 
                0 0 5px #ffaa00,
                0 0 10px #ff8800,
                0 0 15px #ff6600,
                0 0 20px #ff4400,
                0 0 25px #ff2200,
                0 0 30px #ff0000;
        }
        100% {
            text-shadow: 
                0 0 8px #ffff00,
                0 0 15px #ffaa00,
                0 0 20px #ff8800,
                0 0 25px #ff6600,
                0 0 30px #ff4400,
                0 0 35px #ff2200,
                0 0 40px #ff0000;
        }
    }

    /* ============================== */
    /* สไตล์สำหรับเหรียญตราและดาว - แก้ไขใหม่ */
    /* ============================== */
    .player-badge-container {
      position: absolute;
      top: 0;
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      pointer-events: none;
      z-index: 13;
      padding: 0 2px;
      box-sizing: border-box;
    }

    .badge-medal {
      position: relative;
      font-size: 22px;
      filter: drop-shadow(0 0 3px rgba(255,255,255,0.7));
      z-index: 14;
      top: 0;
    }

    .badge-star {
      position: absolute;
      left: 45%;
      transform: translateX(-50%);
      top: 6px;
      font-size: 10px;
      text-shadow: 0 0 3px rgba(255,255,255,0.8);
      z-index: 14;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 1px;
    }

    /* สไตล์สำหรับตัวเลขในดาว - แก้ไขเงาใหม่ */
    .star-count {
      background: white;
      color: black;
      border-radius: 50%;
      padding: 1px 4px;
      font-size: 9px;
      margin-left: 2px;
      font-weight: bold;
      box-shadow: 0 2px 4px rgba(0,0,0,0.3);
      min-width: 12px;
      height: 12px;
      display: flex;
      align-items: center;
      justify-content: center;
      line-height: 1;
    }

    /* ============================== */
    /* Reset Popup Styles - แก้ไขใหม่ตามที่ร้องขอ */
    /* ============================== */
    .reset-popup-overlay {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0, 0, 0, 0.4);
      display: none;
      justify-content: center;
      align-items: center;
      z-index: 2000;
      backdrop-filter: blur(0px);
      opacity: 0;
      transition: all 0.5s cubic-bezier(0.23, 1, 0.32, 1);
    }

    .reset-popup-overlay.active {
      display: flex;
      opacity: 1;
      backdrop-filter: blur(12px);
    }

    .reset-popup-content {
      background: rgba(255, 255, 255, 0.02);
      backdrop-filter: blur(30px);
      border-radius: 26px;
      padding: 25px;
      box-shadow: 
        0 25px 50px rgba(0, 0, 0, 0.4),
        inset 0 1px 0 rgba(255, 255, 255, 0.2),
        inset 0 -1px 0 rgba(0, 0, 0, 0.1);
      border: 1px solid rgba(255, 255, 255, 0.25);
      max-width: 500px;
      width: 90%;
      text-align: center;
      opacity: 0;
      filter: blur(5px);
      transform: scale(0.85) translateY(35px);
      animation: glassBoxIn 0.8s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    }

    /* การ์ด NINGONG Sequence ในป๊อปอัพ */
    .ningong-sequence-section {
      background: rgba(231, 76, 60, 0.7);
      border-radius: 16px;
      padding: 15px;
      margin-bottom: 20px;
      border: 2px solid rgba(255, 255, 255, 0.3);
      backdrop-filter: blur(10px);
    }

    .ningong-sequence-title {
      font-family: 'Orbitron', sans-serif;
      font-size: 18px;
      font-weight: 800;
      color: #fff;
      margin-bottom: 10px;
      text-align: center;
      text-shadow: 0 2px 4px rgba(0, 0, 0, 0.4);
    }

    .ningong-sequence-content {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .ningong-sequence-name {
      font-size: 16px;
      font-weight: 700;
      color: #fff;
      text-shadow: 0 1px 3px rgba(0, 0, 0, 0.4);
    }

    .ningong-sequence-score {
      font-size: 20px;
      font-weight: 800;
      color: #fff;
      text-shadow: 0 2px 5px rgba(0, 0, 0, 0.5);
    }

    /* การ์ดคะแนนรวมของผู้เล่น */
    .total-scores-section {
      margin-bottom: 25px;
    }

    .total-scores-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin-bottom: 15px;
    }

    /* การแสดงผลผู้เล่นตามจำนวน */
    .total-scores-grid.four-players {
      grid-template-columns: repeat(4, 1fr);
    }
    
    .total-scores-grid.five-players {
      grid-template-columns: repeat(3, 1fr);
    }
    
    .total-scores-grid.five-players .total-score-card:nth-child(n+4) {
      grid-column: span 1;
    }
    
    .total-scores-grid.six-players {
      grid-template-columns: repeat(3, 1fr);
    }

    .total-score-card {
      background: rgba(255, 255, 255, 0.08);
      border-radius: 12px;
      padding: 12px 8px;
      border: 1px solid rgba(255, 255, 255, 0.15);
      transition: all 0.3s ease;
      opacity: 0;
      transform: translateY(20px);
      animation: rankItemIn 0.6s cubic-bezier(0.23, 1, 0.32, 1) forwards;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-width: 0;
    }

    .total-score-card:nth-child(1) { animation-delay: 0.3s; }
    .total-score-card:nth-child(2) { animation-delay: 0.4s; }
    .total-score-card:nth-child(3) { animation-delay: 0.5s; }
    .total-score-card:nth-child(4) { animation-delay: 0.6s; }
    .total-score-card:nth-child(5) { animation-delay: 0.7s; }
    .total-score-card:nth-child(6) { animation-delay: 0.8s; }

    .total-score-name {
      font-size: 14px;
      font-weight: 700;
      color: #fff;
      text-shadow: 0 1px 3px rgba(0, 0, 0, 0.4);
      margin-bottom: 5px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      max-width: 100%;
    }

    .total-score-value {
      font-size: 18px;
      font-weight: 800;
      color: #FFD700;
      text-shadow: 0 2px 5px rgba(0, 0, 0, 0.5);
    }

    .reset-popup-actions {
      display: flex;
      gap: 10px;
      justify-content: center;
      flex-wrap: wrap;
    }

    /* ปรับขนาดปุ่มในป๊อปอัพรีเซ็ตให้เท่ากับปุ่มอื่น */
    .reset-popup-actions button {
      border-radius: 50px !important;
      padding: 12px 18px !important; /* ปรับขนาดให้เท่ากับปุ่มอื่น */
      font-weight: 600;
      font-size: 16px;
      transition: all 0.3s;
      min-width: 120px; /* กำหนดความกว้างขั้นต่ำให้เท่ากัน */
    }

    .reset-popup-actions button:hover {
      transform: translateY(-2px);
    }

    .btn-back {
      background: #3498db;
    }

    .btn-back:hover {
      background: #2980b9;
    }

    .btn-clear {
      background: #e74c3c;
    }

    .btn-clear:hover {
      background: #c0392b;
    }

    .btn-cancel {
      background: #95a5a6;
    }

    .btn-cancel:hover {
      background: #7f8c8d;
    }

    /* ============================== */
    /* Liquid Glass Popup Styles */
    /* ============================== */
    
    /* Overlay */
    #ranking-popup {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0, 0, 0, 0.4);
      display: none;
      justify-content: center;
      align-items: flex-start;
      padding-top: 15vh; /* ปรับระดับความสูงตามที่ต้องการ */
      z-index: 2000;
      backdrop-filter: blur(0px);
      opacity: 0;
      transition: all 0.5s cubic-bezier(0.23, 1, 0.32, 1);
    }

    #ranking-popup.active {
      display: flex;
      opacity: 1;
      backdrop-filter: blur(12px);
    }

    /* Glass Box */
    .glass-box {
      background: rgba(255, 255, 255, 0.02);
      backdrop-filter: blur(30px);
      border-radius: 26px;
      padding: 30px;
      box-shadow: 
        0 25px 50px rgba(0, 0, 0, 0.4),
        inset 0 1px 0 rgba(255, 255, 255, 0.2),
        inset 0 -1px 0 rgba(0, 0, 0, 0.1);
      border: 1px solid rgba(255, 255, 255, 0.25);
      max-width: 400px;
      width: 90%;
      text-align: center;
      opacity: 0;
      filter: blur(5px);
      transform: scale(0.85) translateY(35px);
      animation: glassBoxIn 0.8s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    }

    /* Title Animation */
    .glass-box .title {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      font-size: 28px;
      font-weight: 800;
      color: #fff;
      margin-bottom: 25px;
      text-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
      background: none;
      -webkit-text-fill-color: #fff;
      filter: none;
      animation: none;
      opacity: 0;
      transform: translateY(12px);
      animation: titleIn 0.6s ease 0.3s forwards;
    }

    /* Rank Items */
    .rank-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 14px 20px;
      margin: 10px 0;
      background: rgba(255, 255, 255, 0.08);
      border-radius: 16px;
      border: 1px solid rgba(255, 255, 255, 0.15);
      transition: all 0.3s ease;
      opacity: 0;
      transform: translateY(20px);
      animation: rankItemIn 0.6s cubic-bezier(0.23, 1, 0.32, 1) forwards;
    }

    .rank-item:hover {
      transform: translateY(-3px);
      background: rgba(255, 255, 255, 0.12);
      box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
    }

    .rank-left {
      display: flex;
      align-items: center;
      gap: 15px;
    }

    .rank-left span {
      font-size: 28px;
      filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.3));
    }

    .rank-item .name {
      font-size: 18px;
      font-weight: 700;
      color: #fff;
      text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
    }

    .rank-item .score {
      font-size: 24px;
      font-weight: 800;
      color: #FFD700;
      text-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
    }

    /* Rank Item Delays */
    .rank-item:nth-child(1) { animation-delay: 0.75s; }
    .rank-item:nth-child(2) { animation-delay: 0.60s; }
    .rank-item:nth-child(3) { animation-delay: 0.45s; }

    /* Keyframes */
    @keyframes glassBoxIn {
      0% {
        opacity: 0;
        filter: blur(5px);
        transform: scale(0.85) translateY(35px);
      }
      60% {
        opacity: 1;
        filter: blur(0px);
        transform: scale(1.03) translateY(-4px);
      }
      100% {
        opacity: 1;
        filter: blur(0px);
        transform: scale(1) translateY(0);
      }
    }

    @keyframes titleIn {
      0% {
        opacity: 0;
        transform: translateY(12px);
      }
      100% {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes rankItemIn {
      0% {
        opacity: 0;
        transform: translateY(20px);
      }
      100% {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes slideInUp {
      0% {
        opacity: 0;
        transform: translateY(50px);
      }
      100% {
        opacity: 1;
        transform: translateY(0);
      }
    }

    .popup-overlay{position:fixed;top:0;left:0;width:100%;height:100%;background-color:rgba(0,0,0,.7);display:flex;justify-content:center;align-items:center;z-index:1000;animation:fadeIn .3s.ease}
    .popup-content{background:linear-gradient(135deg,#ffd700 0%,#ffed4e 100%);padding:30px;border-radius:15px;box-shadow:0 10px 30px rgba(0,0,0,.3);max-width:500px;width:90%;text-align:center;position:relative;animation:popIn .5s.ease}
    .popup-title{color:#d35400;font-size:24px;margin-bottom:15px;font-weight:700}
    .popup-message{color:#2c3e50;font-size:18px;line-height:1.5;margin-bottom:0}

    .popup-actions{display:flex;gap:10px;justify-content:center;flex-wrap:wrap}
    .btn-cancel,.btn-clear,.btn-back{color:#fff;border:none;padding:10px 20px;font-size:16px;font-weight:600;cursor:pointer;transition:all .3s;border-radius: 50px !important;}
    .btn-cancel:hover,.btn-clear:hover,.btn-back:hover{transform:translateY(-2px)}
    .btn-cancel{background:#95a5a6}
    .btn-clear{background:#e74c3c}
    .btn-back{background:#3498db}

    @keyframes popIn{0%{transform:scale(.8);opacity:0}100%{transform:scale(1);opacity:1}}
    @keyframes fadeIn{0%{opacity:0}100%{opacity:1}}
    @keyframes slideIn{0%{transform:translateY(-50px);opacity:0}100%{transform:translateY(0);opacity:1}}
    @keyframes bounce{0%,20%,50%,80%,100%{transform:translateY(0)}40%{transform:translateY(-10px)}60%{transform:translateY(-5px)}}

    /* ====== สไตล์นับถอยหลังวน ====== */
    :root{
      --cd-bg:#0b1220; --cd-card:#151c2f; --cd-muted:#8ea0b9; --cd-text:#e9efff;
      --cd-circle-gray:#2a2a2a;      --cd-circle-gray-text:#bfbfbf;
      --cd-circle-green:#0d331d;     --cd-circle-green-text:#7cff9a;
      --cd-circle-red:#c86a20;       --cd-circle-red-text:#fff2d6;
    }

    .loop-countdown{
      margin:0;
      padding:16px 10px 20px;
      border-radius:18px;
      color:var(--cd-text);
      background:
        radial-gradient(1200px 800px at 10% 0%,#101833,transparent),
        radial-gradient(900px 600px at 100% 100%,#0e1630,transparent),
        var(--cd-bg);
      -webkit-tap-highlight-color:transparent;
    }
    .loop-countdown .wrap{max-width:520px;margin:14px auto;padding:10px}

    .loop-countdown .topbar{
      display:flex;align-items:flex-start;justify-content:space-between;gap:12px;
      margin-bottom:10px;
    }
    .loop-countdown h2{margin:0;font-size:20px;color:var(--cd-text)}
    .loop-countdown .top-right{
      display:flex;flex-direction:column;align-items:flex-end;gap:6px;min-width:0;
    }
    .loop-countdown .pill{
      display:inline-flex;align-items:center;gap:8px;
      background:rgba(255,255,255,.06);
      border:none;border-radius:999px;padding:8px 12px;
      color:var(--cd-muted);font-size:14px;
      user-select:none;
      box-shadow:0 8px 22px rgba(0,0,0,.25);
    }
    .loop-countdown .pill.sw{cursor:pointer}
    .loop-countdown .pill.sw.paused{opacity:.85}
    .loop-countdown .top-right .pill:last-child{ background:transparent; }

    .loop-countdown .card{
      background:linear-gradient(180deg,rgba(255,255,255,.04),rgba(255,255,255,.02));
      border:none;border-radius:18px;box-shadow:0 16px 40px rgba(0,0,0,.35);
      padding:16px;
    }
    .loop-countdown .display{
      display:flex;align-items:center;justify-content:center;gap:8px;
      margin:6px 0 12px;
    }
    .loop-countdown .time{
      font-variant-numeric:tabular-nums;letter-spacing:1px;font-weight:900;
      font-size:100px;line-height:1;
      background:linear-gradient(180deg,#fff,#a8c7ff);
      -webkit-background-clip:text;background-clip:text;color:transparent;
    }
    .loop-countdown.running .time{font-size:120px;}

    .loop-countdown .grid{display:grid;grid-template-columns:repeat(12,1fr);gap:10px}
    .loop-countdown .span-12{grid-column:1/-1}

    .loop-countdown .picker{
      position:relative;display:grid;grid-template-columns:1fr 1fr;gap:12px;
      height:160px;align-items:center;transition:opacity .3s,height .3s;overflow:hidden;
    }
    .loop-countdown .picker.hidden{opacity:0;height:0;margin:0;pointer-events:none}
    .loop-countdown .wheel{
      position:relative;overflow-y:scroll;height:160px;
      scroll-snap-type:y mandatory;-webkit-overflow-scrolling:touch;
      overscroll-behavior:contain;touch-action:pan-y;
      mask-image:linear-gradient(180deg,transparent 0%, rgba(255,255,255,.65) 25%, rgba(255,255,255,.65) 75%, transparent 100%);
      border:none;background:rgba(255,255,255,.02);
      scrollbar-width:none;-ms-overflow-style:none;
    }
    .loop-countdown .wheel::-webkit-scrollbar{display:none}
    .loop-countdown .wheel ul{list-style:none;margin:0;padding:0}
    .loop-countdown .wheel li{
      height:44px;display:flex;align-items:center;justify-content:center;
      scroll-snap-align:center;font-size:24px;opacity:.35;cursor:pointer;user-select:none;
    }
    .loop-countdown .wheel li.active{font-weight:800;opacity:1}
    .loop-countdown .picker .selectionBar{
      position:absolute;left:0;right:0;top:50%;height:44px;transform:translateY(-50%);
      border-radius:12px;background:rgba(255,255,255,.14);border:none;pointer-events:none;
    }

    .loop-countdown .actionbar{
      position:relative;
      margin-top:14px;
      padding:10px 0 0;
      background:linear-gradient(180deg,transparent,rgba(15,23,48,.55));
    }
    .loop-countdown .circle-row{
      display:flex;align-items:center;justify-content:space-between;gap:16px;
      max-width:520px;margin:0 auto;
      padding:0 16px;
    }
    .loop-countdown .btn-circle{
      appearance:none;border:none;cursor:pointer;
      width:min(24vw,84px);aspect-ratio:1/1;border-radius:50%;
      display:flex;align-items:center;justify-content:center;
      font-weight:800;letter-spacing:.3px;font-size:clamp(13px,3.6vw,17px);
      transition:transform .12s ease,box-shadow .12s ease,opacity .12s.ease;
      box-shadow:0 8px 22px rgba(0,0,0,.35);
      user-select:none;
    }
    .loop-countdown .btn-circle:active{transform:scale(.98)}
    .loop-countdown .btn-circle:disabled{opacity:.55;cursor:not-allowed}
    .loop-countdown .btn-reset{background:var(--cd-circle-gray);color:var(--cd-circle-gray-text)}
    .loop-countdown .btn-start{background:var(--cd-circle-green);color:var(--cd-circle-green-text)}
    .loop-countdown .btn-stop {background:var(--cd-circle-red);color:var(--cd-circle-red-text)}

    @media(max-width:768px){
      .loop-countdown .time{font-size:72px}
      .loop-countdown.running .time{font-size:88px}
      .loop-countdown .circle-row{
        padding:0 12px;
      }
    }

    /* ===== ป๊อปอัพนับถอยหลังวน Overlay ===== */
    .loop-countdown-overlay{
      position:fixed;
      inset:0;
      background:rgba(0,0,0,.65);
      display:none;
      justify-content:center;
      align-items:flex-start;
      padding-top: 15vh; 
      z-index:1200;
      animation:fadeIn .3s ease;
      cursor:pointer;
    }
    .loop-countdown-modal{
      position:relative;
      width:100%;
      max-width:560px;
      padding:6px;
      border-radius:22px;
      box-shadow:0 18px 45px rgba(0,0,0,.45);
      animation:popIn .35s ease;
      cursor:default;
    }
    .loop-countdown-modal .card{
      cursor:default;
    }
    .loop-countdown-modal .topbar{
      cursor:pointer;
    }

    @media (max-width:768px){
      .container{padding:15px}
      .title{font-size:48px;letter-spacing:4px;margin-top:10px;margin-bottom:10px}
      th,td{padding:10px;min-width:90px}
      .round-col{min-width:75px;width:75px}
      .start-btn{width:33.333%;margin:16px auto 0 auto}
      .add-top-btn{padding:10px 14px}
      .chips{gap:6px}
      .chip{padding:7px 10px}
      .header-datetime{font-size:.95rem}
      .popup-content{padding:20px}
      .popup-title{fontSize:20px}
      .popup-message{fontSize:16px}
      .player-notice{width:18px;height:18px;font-size:9px;top:-6px}
      .player-header{padding-top: 20px !important}
      .ningong-panel{gap:6px}
      .ningong-title{font-size:0.9rem}
      .ningong-input{width:60px;font-size:16px}
      .glass-box{padding:20px}
      .glass-box .title{font-size:24px}
      .rank-item{padding:10px 15px}
      .rank-left span{font-size:24px}
      .rank-item .name{font-size:16px}
      .rank-item .score{font-size:20px}
      .reset-popup-content{padding:20px;max-width:450px}
      .ningong-sequence-section{padding:12px}
      .ningong-sequence-title{font-size:16px}
      .ningong-sequence-name{font-size:14px}
      .ningong-sequence-score{font-size:18px}
      .total-score-card{padding:10px 6px}
      .total-score-name{font-size:13px}
      .total-score-value{font-size:16px}
      .reset-popup-actions button{padding:8px 16px;font-size:14px}
      
      /* ปุ่มรีเซ็ตบนมือถือ */
      .reset-btn{
        width: 45px;
        height: 45px;
      }
      
      /* NINGONG Panel บนมือถือ */
      .ningong-input[type="text"]:first-of-type {
        width: 30px !important;
        font-size: 14px;
      }
      .ningong-input[type="text"]:last-of-type {
        width: 140px !important;
        font-size: 14px;
      }
      
      /* ปรับขนาดตัวอักษรในป้ายรอบสำหรับมือถือ */
      .timer-container.round-badge {
        font-size: 1.1rem;
        padding: 10px 18px;
      }
      
      /* ปรับขนาดเหรียญและดาวบนมือถือ */
      .badge-medal { font-size: 12px; }
      .badge-star { font-size: 10px; }
      .star-count { 
        font-size: 8px; 
        min-width: 10px; 
        height: 10px; 
        padding: 0px 3px; 
      }
    }
  </style>
  <!-- html2canvas สำหรับบันทึกเป็นรูปภาพ -->
  <script src="https://html2canvas.hertzen.com/dist/html2canvas.min.js"></script>
</head>
<body>
  <!-- Liquid Glass Popup สำหรับสรุปอันดับ NINGONG -->
  <div id="ranking-popup" style="display:none;">
    <div class="glass-box">
      <h2 class="title">🏆 สรุปอันดับ NINGONG</h2>
      <div class="rank-item">
        <div class="rank-left"><span>🥇</span> <div class="name" id="rank1-name"></div></div>
        <div class="score" id="rank1-score"></div>
      </div>
      <div class="rank-item">
        <div class="rank-left"><span>🥈</span> <div class="name" id="rank2-name"></div></div>
        <div class="score" id="rank2-score"></div>
      </div>
      <div class="rank-item">
        <div class="rank-left"><span>🥉</span> <div class="name" id="rank3-name"></div></div>
        <div class="score" id="rank3-score"></div>
      </div>
    </div>
  </div>

  <!-- ป๊อปอัพรีเซ็ตใหม่ตามที่ร้องขอ -->
  <div id="reset-modal" class="reset-popup-overlay" style="display:none;">
    <div class="reset-popup-content">
      <!-- การ์ด NINGONG Sequence -->
      <div class="ningong-sequence-section">
        <div class="ningong-sequence-title">NINGONG</div>
        <div class="ningong-sequence-content">
          <span class="ningong-sequence-name" id="ningong-sequence-name">-</span>
          <span class="ningong-sequence-score" id="ningong-sequence-score">0</span>
        </div>
      </div>

      <!-- การ์ดคะแนนรวมของผู้เล่น -->
      <div class="total-scores-section">
        <div class="total-scores-grid" id="total-scores-grid">
          <!-- การ์ดคะแนนรวมของผู้เล่นจะถูกเพิ่มที่นี่โดย JavaScript -->
        </div>
      </div>

      <div class="reset-popup-actions">
        <button id="reset-back-btn" class="btn-back">หน้าแรก</button>
        <button id="reset-clear-btn" class="btn-clear">ล้างข้อมูล</button>
        <button id="reset-cancel-btn" class="btn-cancel">ยกเลิก</button>
      </div>
    </div>
  </div>

  <div class="container">
    <!-- หน้า NINGONG -->
    <div id="setup-page" class="page active">
      <div class="setup-header"><div class="title">NINGONG</div></div>

      <div class="count-row">
        <div class="player-count">จำนวนผู้เล่นปัจจุบัน: <span id="player-count">4</span>/6</div>
        <button id="add-player-btn" class="add-top-btn">+ เพิ่มผู้เล่น</button>
      </div>

      <div class="quick-add">
        <div class="quick-add-label">เลือกผู้เล่น:</div>
        <div class="chips" id="quick-add-chips">
          <button class="chip" data-name="JIK">JIK</button>
          <button class="chip" data-name="LEM">LEM</button>
          <button class="chip" data-name="MAN">MAN</button>
          <button class="chip" data-name="FEE">FEE</button>
          <button class="chip" data-name="SEK">SEK</button>
        </div>
      </div>

      <div id="player-inputs"></div>

      <button id="start-game-btn" class="start-btn">เริ่มเกมส์ใหม่</button>
    </div>

    <!-- หน้าตารางคะแนน -->
    <div id="game-page" class="page">
      <div class="header-row">
        <h1 style="text-align:left;margin:0;">ตารางคะแนน</h1>
        <div id="start-datetime" class="header-datetime" aria-label="เวลาเริ่มเกม"></div>
      </div>

      <div class="timer-row">
        <!-- NINGONG Panel ที่เพิ่มเข้ามา -->
        <div class="ningong-panel">
          <h3 class="ningong-title">NINGONG</h3>
          <div class="ningong-fields">
            <input id="ningong-num"
                   class="ningong-input"
                   type="text"
                   maxlength="2"
                   inputmode="numeric"
                   placeholder="">
            <input id="ningong-text"
                   class="ningong-input"
                   type="text"
                   maxlength="30"
                   placeholder="">
          </div>
        </div>

        <!-- นาฬิกาจับเวลาที่จะแปลงร่างเป็นป้ายรอบ -->
        <span id="timer-status" class="timer-status">หยุด</span>
        <div id="timer-container" class="timer-container" title="ดับเบิลคลิกเพื่อหยุด/เล่นต่อ">
          <span id="timer">00:00:00</span>
        </div>
      </div>

      <div class="table-container">
        <table id="score-table">
          <thead><tr id="player-headers"><th class="round-header round-col">รอบ</th></tr></thead>
          <tbody id="score-body"></tbody>
          <tfoot id="score-footer"></tfoot>
        </table>
      </div>

      <div class="controls-row">
        <div class="controls-left">
          <button id="new-round-btn">เพิ่มรอบ</button>
          <button id="remove-round-btn" class="danger" style="display:none">ลบรอบ</button>
        </div>

        <div class="controls-right">
          <button id="reset-game-btn" class="reset-btn" title="รีเซตเกม"><i class="fas fa-redo-alt"></i></button>
          <button id="save-image-btn" class="save-btn">ผลคะแนน</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ป๊อปอัพนับถอยหลังวน -->
  <div id="loop-countdown-overlay" class="loop-countdown-overlay" style="display:none;">
    <div class="loop-countdown-modal">
      <div id="loop-countdown" class="loop-countdown">
        <div class="wrap">
          <div class="topbar">
            <h2>นับถอยหลังวน</h2>
            <div class="top-right">
              <span id="stopwatch" class="pill sw" title="คลิก = หยุด/เดินต่อ • ดับเบิลคลิก = รีเซ็ต">00:00:00</span>
              <span class="pill">รอบที่ <strong id="cycles">0</strong></span>
            </div>
          </div>

          <div class="card">
            <div class="display">
              <div id="time" class="time">00:30</div>
            </div>

            <div class="grid" style="align-items:end">
              <div class="span-12">
                <div class="picker" id="pickerArea">
                  <div class="wheel" id="minWheel" aria-label="เลือกนาที"><ul id="minList"></ul></div>
                  <div class="wheel" id="secWheel" aria-label="เลือกวินาที"><ul id="secList"></ul></div>
                  <div class="selectionBar"></div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="actionbar">
          <div class="circle-row">
            <button id="resetBtn" class="btn-circle btn-reset" aria-label="รีเซ็ต">รีเซ็ต</button>
            <button id="toggleBtn" class="btn-circle btn-start" aria-label="เริ่ม">เริ่ม</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- สคริปต์หลักเกม NINGONG -->
  <script>
    document.addEventListener('DOMContentLoaded', () => {
      let players = [];
      let rounds = [];
      let timerInterval = null;
      let startTime = 0;
      let elapsed = 0;
      let paused = false;

      // ตัวแปรสำหรับจัดการป้ายรอบใหม่
      let lastShownRound = 0;
      let badgeTimeout = null;
      let isShowingBadge = false;

      const setupPage = document.getElementById('setup-page');
      const gamePage  = document.getElementById('game-page');
      const playerInputsContainer = document.getElementById('player-inputs');
      const playerCountElement    = document.getElementById('player-count');
      const addPlayerBtn          = document.getElementById('add-player-btn');
      const startGameBtn          = document.getElementById('start-game-btn');
      const playerHeaders         = document.getElementById('player-headers');
      const scoreBody             = document.getElementById('score-body');
      const scoreFooter           = document.getElementById('score-footer');
      const newRoundBtn           = document.getElementById('new-round-btn');
      const removeRoundBtn        = document.getElementById('remove-round-btn');
      const saveImageBtn          = document.getElementById('save-image-btn');
      const resetGameBtn          = document.getElementById('reset-game-btn');
      const timerContainer        = document.getElementById('timer-container');
      const timerElement          = document.getElementById('timer');
      const timerStatus           = document.getElementById('timer-status');
      const quickAddChips         = document.getElementById('quick-add-chips');
      const startDatetimeEl       = document.getElementById('start-datetime');

      const resetModal = document.getElementById('reset-modal');
      const resetCancelBtn = document.getElementById('reset-cancel-btn');
      const resetClearBtn = document.getElementById('reset-clear-btn');
      const resetBackBtn = document.getElementById('reset-back-btn');
      const totalScoresGrid = document.getElementById('total-scores-grid');

      // การ์ด NINGONG Sequence
      const ningongSequenceName = document.getElementById('ningong-sequence-name');
      const ningongSequenceScore = document.getElementById('ningong-sequence-score');

      const pad = n => n.toString().padStart(2,'0');
      const hasThreeEnglish = (str) => ((str.match(/[A-Za-z]/g) || []).length) >= 3;
      const norm = s => (s||'').trim().toUpperCase();

      // ฟังก์ชันแสดงป้ายรอบใหม่ - ใช้กล่องนาฬิกาเดิม
      function showRoundBadge(roundNumber) {
        if (isShowingBadge) return; // ป้องกันการแสดงซ้อน
        
        isShowingBadge = true;
        
        // แปลงกล่องนาฬิกาเป็นป้ายรอบ
        timerContainer.classList.add('round-badge');
        timerElement.textContent = `ยกที่ ${roundNumber}`;
        
        // ซ่อนสถานะนาฬิกาชั่วคราว
        timerStatus.style.display = 'none';
        
        // ตั้งเวลาให้กลับสู่โหมดนาฬิกาหลังจาก 3 วินาที
        setTimeout(() => {
          hideRoundBadge();
        }, 3000);
      }

      // ฟังก์ชันซ่อนป้ายรอบและกลับสู่โหมดนาฬิกา
      function hideRoundBadge() {
        timerContainer.classList.remove('round-badge');
        updateTimerUI(); // อัพเดทเวลาปัจจุบัน
        timerStatus.style.display = paused ? 'inline-flex' : 'none';
        isShowingBadge = false;
      }

      // ฟังก์ชันกระตุ้นป้ายตามรอบ
      function triggerRoundBadge(roundNumber) {
        // ตรวจสอบว่าเป็นรอบใหม่และยังไม่ได้แสดง
        if (roundNumber > lastShownRound) {
          lastShownRound = roundNumber;
          showRoundBadge(roundNumber);
        }
      }

      // ฟังก์ชันตรวจสอบรอบอัตโนมัติ
      function autoCheckRoundBadge() {
        // ตรวจสอบว่าทุกช่องคะแนนถูกกรอกครบแล้วหรือไม่
        if (allScoresFilled()) {
          // ถ้าครบทุกช่อง ไม่ต้องแสดงป้าย
          return;
        }
        
        // นับจำนวนรอบที่กรอกครบแล้ว
        let completedRounds = 0;
        for (let i = 0; i < rounds.length; i++) {
          if (isRoundComplete(i)) {
            completedRounds++;
          } else {
            break; // หยุดนับเมื่อเจอรอบแรกที่ยังไม่สมบูรณ์
          }
        }
        
        // รอบถัดไป = จำนวนรอบที่กรอกครบแล้ว + 1
        const nextRound = completedRounds + 1;
        
        // กระตุ้นป้ายถ้าเป็นรอบใหม่
        triggerRoundBadge(nextRound);
      }

      // ฟังก์ชันรีเซ็ตสถานะป้ายเมื่อเริ่มเกมใหม่
      function resetBadgeState() {
        lastShownRound = 0;
        isShowingBadge = false;
        if (badgeTimeout) {
          clearTimeout(badgeTimeout);
          badgeTimeout = null;
        }
        
        // กลับสู่โหมดนาฬิกา
        hideRoundBadge();
      }

      // ข้อมูลสำหรับ Liquid Glass Popup
      const initialBadgeValues = {
        'MAN': 16,
        'JIK': 14,
        'FEE': 14,
        'LEM': 11,
        'SEK': 10
      };

      const BASE_MIN_W = 44;
      let measureSpan = null;
      function ensureMeasureSpan(){
        if (!measureSpan){
          measureSpan = document.createElement('span');
          measureSpan.style.position = 'absolute';
          measureSpan.style.left = '-9999px';
          measureSpan.style.top = '-9999px';
          measureSpan.style.whiteSpace = 'pre';
          document.body.appendChild(measureSpan);
        }
      }
      function setSelectAutoWidth(sel){
        ensureMeasureSpan();
        const style = getComputedStyle(sel);
        measureSpan.style.fontSize = style.fontSize;
        measureSpan.style.fontFamily = style.fontFamily;
        measureSpan.style.fontWeight = style.fontWeight;
        measureSpan.textContent = sel.options[sel.selectedIndex]?.text || ' ';
        const textW = measureSpan.getBoundingClientRect().width;
        const padW = parseFloat(style.paddingLeft) + parseFloat(style.paddingRight);
        const borderW = parseFloat(style.borderLeftWidth) + parseFloat(style.borderRightWidth);
        let w = Math.ceil(textW + padW + borderW);
        if (w < BASE_MIN_W) w = BASE_MIN_W;
        sel.style.width = w + 'px';
      }

      function fixTableHeaders() {
        const thead = document.querySelector('thead');
        const firstColumnCells = document.querySelectorAll('.round-header');
        if (thead) {
          thead.style.position = 'sticky';
          thead.style.top = '0';
          thead.style.zIndex = '10';
        }
        firstColumnCells.forEach(cell => {
          cell.style.position = 'sticky';
          cell.style.left = '0';
          cell.style.zIndex = '11';
        });
      }

      function saveGameToStorage() {
        const gameData = {
          players: players,
          rounds: rounds,
          timer: { elapsed: elapsed, paused: paused },
          timestamp: new Date().toISOString()
        };
        localStorage.setItem('ningongGameData', JSON.stringify(gameData));
      }
      function loadGameFromStorage() {
        const savedData = localStorage.getItem('ningongGameData');
        if (savedData) {
          try { return JSON.parse(savedData); } catch (e) { console.error('Error loading saved game:', e); }
        }
        return null;
      }

      // ฟังก์ชันตรวจสอบว่าทุกช่องคะแนนถูกกรอกครบแล้วหรือไม่
      function allScoresFilled() {
        if (!rounds.length) return false;
        for (let r = 0; r < rounds.length; r++) {
          if (rounds[r].scores.some(s => s === null)) return false;
        }
        return true;
      }

      // ฟังก์ชันอัพเดทสีปุ่มบันทึกและรีเซ็ต
      function updateButtonColors() {
        const allFilled = allScoresFilled();
        
        if (allFilled) {
          saveImageBtn.classList.add('completed');
          resetGameBtn.classList.add('completed');
        } else {
          saveImageBtn.classList.remove('completed');
          resetGameBtn.classList.remove('completed');
        }
      }

      // ฟังก์ชันตรวจสอบว่ามีการกรอกคะแนนแล้วหรือไม่
      function hasAnyScore() {
        if (!rounds.length) return false;
        for (let r = 0; r < rounds.length; r++) {
          if (rounds[r].scores.some(s => s !== null)) return true;
        }
        return false;
      }

      // ==============================
      // ฟังก์ชันใหม่สำหรับช่วงที่ 2: Sequence
      // ==============================

      // ฟังก์ชันคำนวณ sequence สำหรับผู้เล่นหนึ่งคน
      function computeSequencesForColumn(colIndex) {
        const scores = rounds.map(round => round.scores[colIndex]);
        let sequences = [];
        let currentSequence = [];
        let inSequence = false;
        let sequenceStartIndex = -1;

        for (let i = 0; i < scores.length; i++) {
          const score = scores[i];
          
          // ถ้าเจอ 0 และยังไม่อยู่ใน sequence ให้เริ่ม sequence ใหม่
          if (score === 0 && !inSequence) {
            inSequence = true;
            sequenceStartIndex = i;
            currentSequence = [0];
          }
          // ถ้าอยู่ใน sequence และเจอ 0, 1, หรือ 2 ให้เพิ่มเข้า sequence
          else if (inSequence && (score === 0 || score === 1 || score === 2)) {
            currentSequence.push(score);
          }
          // ถ้าอยู่ใน sequence และเจอ 3 ให้จบ sequence
          else if (inSequence && score === 3) {
            // เก็บ sequence ก่อนจบ (ไม่รวม 3)
            if (currentSequence.length > 0) {
              sequences.push({
                length: currentSequence.length,
                startIndex: sequenceStartIndex,
                sequence: [...currentSequence]
              });
            }
            currentSequence = [];
            inSequence = false;
            sequenceStartIndex = -1;
          }
          // ถ้าอยู่ใน sequence และเจอ null หรือคะแนนอื่น ให้จบ sequence
          else if (inSequence && (score === null || score > 3)) {
            if (currentSequence.length > 0) {
              sequences.push({
                length: currentSequence.length,
                startIndex: sequenceStartIndex,
                sequence: [...currentSequence]
              });
            }
            currentSequence = [];
            inSequence = false;
            sequenceStartIndex = -1;
          }
        }

        // ถ้ายังอยู่ใน sequence เมื่อจบแถว ให้นับ sequence นี้ด้วย
        if (inSequence && currentSequence.length > 0) {
          sequences.push({
            length: currentSequence.length,
            startIndex: sequenceStartIndex,
            sequence: [...currentSequence]
          });
        }

        // หา sequence ที่ยาวที่สุด
        if (sequences.length === 0) return 0;
        
        let maxLength = 0;
        sequences.forEach(seq => {
          if (seq.length > maxLength) {
            maxLength = seq.length;
          }
        });
        
        return maxLength;
      }

      // ฟังก์ชันคำนวณ sequence ทั้งหมดสำหรับทุกคอลัมน์
      function getAllColumnsSequenceCounts() {
        const sequenceCounts = [];
        for (let i = 0; i < players.length; i++) {
          sequenceCounts.push(computeSequencesForColumn(i));
        }
        return sequenceCounts;
      }

      // ฟังก์ชันหาคอลัมน์ที่มี sequence มากที่สุด
      function getColumnWithMaxSequences(sequenceCounts) {
        let maxCount = -1;
        let maxIndexes = [];
        
        for (let i = 0; i < sequenceCounts.length; i++) {
          if (sequenceCounts[i] > maxCount) {
            maxCount = sequenceCounts[i];
            maxIndexes = [i];
          } else if (sequenceCounts[i] === maxCount) {
            maxIndexes.push(i);
          }
        }
        
        return maxIndexes;
      }

      // ฟังก์ชันตรวจสอบ sequence ล่าสุด (พบ 0 ล่าสุด)
      function getLatestSequenceIndexes() {
        const latestIndexes = [];
        
        // เริ่มจากรอบล่าสุดและไล่ย้อนกลับ
        for (let r = rounds.length - 1; r >= 0; r--) {
          for (let p = 0; p < players.length; p++) {
            // ถ้าพบคะแนน 0 (เริ่ม sequence) และยังไม่มีคะแนน 3 ในคอลัมน์นั้น
            const score = rounds[r].scores[p];
            if (score === 0 && !latestIndexes.includes(p)) {
              // ตรวจสอบว่ายังไม่มีคะแนน 3 ในคอลัมน์นี้หลังจากพบ 0
              let hasThreeAfterZero = false;
              for (let checkR = r + 1; checkR < rounds.length; checkR++) {
                if (rounds[checkR].scores[p] === 3) {
                  hasThreeAfterZero = true;
                  break;
                }
              }
              
              if (!hasThreeAfterZero) {
                latestIndexes.push(p);
              }
            }
          }
        }
        
        return latestIndexes;
      }

      // ฟังก์ชันอัพเดทป้ายผู้เล่นตาม sequence - แก้ไขใหม่ตามเงื่อนไขใหม่
      function updatePlayerBadgesBySequence() {
        const sequenceCounts = getAllColumnsSequenceCounts();
        const maxSequenceIndexes = getColumnWithMaxSequences(sequenceCounts);
        
        // หา sequence ล่าสุด (คอลัมน์ที่มีการพบ 0 ล่าสุด)
        const latestSequenceIndexes = getLatestSequenceIndexes();
        
        const headerCells = document.querySelectorAll('#player-headers th.player-header');
        
        headerCells.forEach((header, playerIndex) => {
          const sequenceCount = sequenceCounts[playerIndex];
          
          let notice = header.querySelector('.player-notice');
          
          if (!notice) {
            notice = document.createElement('div');
            notice.className = 'player-notice';
            header.appendChild(notice);
          }
          
          // ตั้งค่าป้ายตามจำนวน sequence
          notice.textContent = sequenceCount > 0 ? sequenceCount : '';
          
          // ตั้งค่าสีป้ายตามเงื่อนไขใหม่
          const isMaxSequence = maxSequenceIndexes.includes(playerIndex) && sequenceCount > 0;
          const isLatestSequence = latestSequenceIndexes.includes(playerIndex);
          
          // เงื่อนไขใหม่ตามที่ร้องขอ
          if (isMaxSequence && isLatestSequence) {
            // sequence มากที่สุดและล่าสุด
            notice.className = 'player-notice sequence-max-latest';
          } else if (isMaxSequence) {
            // sequence มากที่สุด
            notice.className = 'player-notice sequence-max';
          } else if (isLatestSequence) {
            // sequence ล่าสุด
            notice.className = 'player-notice sequence-latest';
          } else if (sequenceCount > 0) {
            // sequence ปกติ
            notice.className = 'player-notice sequence-normal';
          } else {
            // ไม่มี sequence
            notice.className = 'player-notice empty';
          }
        });
      }

      // ฟังก์ชันรีเซ็ตป้ายก่อนเริ่มเกม - แก้ไขแล้ว
      function resetBadgeBeforeGame() {
        const headerCells = document.querySelectorAll('#player-headers th.player-header');
        
        // เก็บค่าป้ายเริ่มต้นตามชื่อผู้เล่น
        const playerBadges = [];
        headerCells.forEach((header, playerIndex) => {
          const playerName = players[playerIndex];
          const badgeValue = initialBadgeValues[playerName] || 0;
          playerBadges.push({ index: playerIndex, value: badgeValue, name: playerName });
        });
        
        // เรียงลำดับตามค่าป้ายจากมากไปน้อย
        playerBadges.sort((a, b) => b.value - a.value);
        
        // กำหนดอันดับและสีป้าย
        let currentRank = 1;
        let currentValue = null;
        
        for (let i = 0; i < playerBadges.length; i++) {
          const { index, value, name } = playerBadges[i];
          
          // ข้ามผู้เล่นที่ไม่มีค่าป้าย
          if (value === 0) continue;
          
          // กำหนดอันดับ (ถ้าค่าเท่ากันให้อันดับเดียวกัน)
          if (value !== currentValue) {
            currentRank = i + 1;
            currentValue = value;
          }
          
          const header = headerCells[index];
          let notice = header.querySelector('.player-notice');
          
          if (!notice) {
            notice = document.createElement('div');
            notice.className = 'player-notice';
            header.appendChild(notice);
          }
          
          notice.textContent = value;
          
          // กำหนดสีตามอันดับ
          if (currentRank === 1) {
            notice.className = 'player-notice badge-gold';
          } else if (currentRank === 2) {
            notice.className = 'player-notice badge-silver';
          } else if (currentRank === 3) {
            notice.className = 'player-notice badge-bronze';
          } else {
            notice.className = 'player-notice badge-none';
          }
        }
      }

      // ฟังก์ชันอัพเดทป้ายผู้เล่นทั้งหมด
      function updateAllPlayerBadges() {
        const hasScores = hasAnyScore();
        
        if (hasScores) {
          // ช่วงที่ 2: แสดง sequence
          updatePlayerBadgesBySequence();
        } else {
          // ช่วงที่ 1: แสดงค่าคงที่
          resetBadgeBeforeGame();
        }
      }

      // ==============================
      // ฟังก์ชันสำหรับเหรียญและดาว - แก้ไขใหม่
      // ==============================

      // ฟังก์ชันคำนวณสถิติราชาต่อเนื่องใหม่ (นับทุกๆ 3 รอบ)
      function calculateMaxStreakStats() {
        const streakStats = Array(players.length).fill(0);
        
        for (let p = 0; p < players.length; p++) {
          let streakGroups = 0;
          let roundCount = 0;
          
          for (let r = 0; r < rounds.length; r++) {
            const roundMax = getMaxScore(r);
            const score = rounds[r].scores[p];
            
            // ตรวจสอบว่าเป็นราชาในรอบนี้
            if (score !== null && score === roundMax && roundMax > 0) {
              roundCount++;
              
              // ทุกๆ 3 รอบให้นับเป็น 1 สถิติ
              if (roundCount % 3 === 0) {
                streakGroups++;
              }
            } else {
              // รีเซ็ตนับเมื่อไม่ใช่ราชา
              roundCount = 0;
            }
          }
          
          // นับสถิติจากกลุ่มที่ครบ 3 รอบ
          streakStats[p] = streakGroups;
        }
        
        return streakStats;
      }

      // ฟังก์ชันหาผู้เล่นที่มีคะแนนรวมสูงสุด
      function getTopTotalScorePlayers() {
        const totals = calculateTotalScores();
        const maxTotal = Math.max(...totals);
        
        // คืน array ของ index ผู้เล่นที่มีคะแนนรวมสูงสุด (และไม่ใช่ 0)
        return totals.map((score, index) => ({ score, index }))
          .filter(item => item.score === maxTotal && item.score > 0)
          .map(item => item.index);
      }

      // ฟังก์ชันสร้าง HTML สำหรับดาว
      function createStarBadge(streakCount) {
        if (streakCount === 0) return '';
        
        let stars = '';
        if (streakCount <= 3) {
          // ⭐, ⭐⭐, ⭐⭐⭐
          stars = '⭐'.repeat(streakCount);
        } else {
          // ⭐X (X = จำนวนสถิติ)
          stars = `⭐<span class="star-count">${streakCount}</span>`;
        }
        
        return `<div class="badge-star">${stars}</div>`;
      }

      // ฟังก์ชันอัพเดทเหรียญตราและดาว
      function updateMedalAndStarBadges() {
        const headerCells = document.querySelectorAll('#player-headers th.player-header');
        const topPlayers = getTopTotalScorePlayers();
        const streakStats = calculateMaxStreakStats();
        
        headerCells.forEach((header, playerIndex) => {
          // ล้าง badge เก่า
          const oldContainer = header.querySelector('.player-badge-container');
          if (oldContainer) oldContainer.remove();
          
          const hasMedal = topPlayers.includes(playerIndex);
          const streakCount = streakStats[playerIndex];
          const hasStars = streakCount > 0;
          
          // สร้าง badge container ใหม่ถ้าต้องการแสดงอะไรสักอย่าง
          if (hasMedal || hasStars) {
            const badgeContainer = document.createElement('div');
            badgeContainer.className = 'player-badge-container';
            
            // เพิ่มเหรียญตราถ้ามี
            if (hasMedal) {
              badgeContainer.innerHTML += '<div class="badge-medal">🎖️</div>';
            }
            
            // เพิ่มดาวถ้ามี
            if (hasStars) {
              badgeContainer.innerHTML += createStarBadge(streakCount);
            }
            
            header.appendChild(badgeContainer);
          }
        });
      }

      // ==============================
      // ฟังก์ชันสำหรับ NINGONG Panel
      // ==============================

      // ฟังก์ชันดึงค่าป้าย
      function getHighestBadgeInfo() {
        const headers = document.querySelectorAll('#player-headers th.player-header');

        let maxValue = -1;
        let maxNames = [];

        headers.forEach((header, idx) => {
            const badge = header.querySelector('.player-notice');
            if (!badge) return;

            const value = parseInt(badge.textContent);
            if (isNaN(value)) return;

            if (value > maxValue) {
                maxValue = value;
                maxNames = [players[idx]];
            } else if (value === maxValue) {
                maxNames.push(players[idx]);
            }
        });

        return { maxValue, maxNames };
      }

      // ฟังก์ชันเติมค่าในช่อง
      function updateNingongPanel() {
        const { maxValue, maxNames } = getHighestBadgeInfo();

        const numBox  = document.getElementById('ningong-num');
        const textBox = document.getElementById('ningong-text');

        if (!numBox || !textBox) return;

        numBox.value = (maxValue >= 0)
            ? String(maxValue)
            : '';

        textBox.value = (maxNames.length > 0)
            ? maxNames.join(' ')
            : '';
      }

      // ==============================
      // ฟังก์ชันสำหรับการ์ด NINGONG Sequence
      // ==============================

      // ฟังก์ชันอัพเดทการ์ด NINGONG Sequence
      function updateNingongSequenceCard() {
        const sequenceCounts = getAllColumnsSequenceCounts();
        const maxSequenceIndexes = getColumnWithMaxSequences(sequenceCounts);
        
        if (maxSequenceIndexes.length > 0 && sequenceCounts[maxSequenceIndexes[0]] > 0) {
          const maxSequenceCount = sequenceCounts[maxSequenceIndexes[0]];
          const maxSequencePlayer = players[maxSequenceIndexes[0]];
          
          ningongSequenceName.textContent = maxSequencePlayer;
          ningongSequenceScore.textContent = maxSequenceCount;
        } else {
          ningongSequenceName.textContent = '-';
          ningongSequenceScore.textContent = '0';
        }
      }

      // ==============================
      // ฟังก์ชันสำหรับ Liquid Glass Popup
      // ==============================

      // 1) ดึงรายชื่อ + คะแนนจาก initialBadgeValues เท่านั้น
      function getTopPlayers() {
        // แปลง object เป็น array และเรียงจากค่ามากไปน้อย
        const sortedPlayers = Object.entries(initialBadgeValues)
          .sort((a, b) => b[1] - a[1])
          .slice(0, 3); // เลือกเฉพาะ 3 อันดับแรก

        return sortedPlayers;
      }

      // 2) อัปเดตข้อมูลใน Liquid Glass Popup
      function updatePopup() {
        const top3 = getTopPlayers();

        // เติมข้อมูลอันดับที่ 1
        if (top3[0]) {
          document.getElementById("rank1-name").textContent  = top3[0][0];
          document.getElementById("rank1-score").textContent = top3[0][1];
        }

        // เติมข้อมูลอันดับที่ 2
        if (top3[1]) {
          document.getElementById("rank2-name").textContent  = top3[1][0];
          document.getElementById("rank2-score").textContent = top3[1][1];
        }

        // เติมข้อมูลอันดับที่ 3
        if (top3[2]) {
          document.getElementById("rank3-name").textContent  = top3[2][0];
          document.getElementById("rank3-score").textContent = top3[2][1];
        }
      }

      // 3) แสดง Popup ใหม่แทนอันเก่า (ออโต้)
      function showNewPopup() {
        // อัปเดตข้อมูล
        updatePopup();

        // แสดง popup
        const popup = document.getElementById("ranking-popup");
        popup.style.display = "flex";

        // เรียก animation ใหม่ (สำคัญ!)
        popup.classList.remove("active");
        void popup.offsetWidth;      // reset animation
        popup.classList.add("active");
      }

      // 5) ปิด popup เมื่อคลิกด้านนอก
      document.getElementById("ranking-popup").addEventListener("click", e=>{
        if(e.target.id === "ranking-popup"){
          e.target.style.display = "none";
        }
      });

      // ==============================
      // ฟังก์ชันสำหรับป๊อปอัพรีเซ็ตใหม่
      // ==============================

      // ฟังก์ชันคำนวณคะแนนรวมของผู้เล่นทั้งหมด
      function calculateTotalScores() {
        const totals = Array(players.length).fill(0);
        
        rounds.forEach((round) => {
          round.scores.forEach((score, i) => {
            if (score !== null) {
              totals[i] += score;
            }
          });
        });
        
        return totals;
      }

      // ฟังก์ชันแสดงอันดับคะแนนรวมในป๊อปอัพรีเซ็ต
      function showResetRankings() {
        const totals = calculateTotalScores();
        
        // สร้างอาร์เรย์ของวัตถุที่มีชื่อผู้เล่นและคะแนนรวม
        const playerScores = players.map((name, index) => ({
          name: name,
          score: totals[index]
        }));
        
        // เรียงลำดับจากคะแนนมากไปน้อย
        playerScores.sort((a, b) => b.score - a.score);
        
        // อัพเดทการ์ด NINGONG Sequence
        updateNingongSequenceCard();
        
        // ล้างการ์ดคะแนนรวมเก่า
        totalScoresGrid.innerHTML = '';
        
        // ตั้งค่าโครงสร้างกริดตามจำนวนผู้เล่น
        if (players.length === 4) {
          totalScoresGrid.className = 'total-scores-grid four-players';
        } else if (players.length === 5) {
          totalScoresGrid.className = 'total-scores-grid five-players';
        } else if (players.length === 6) {
          totalScoresGrid.className = 'total-scores-grid six-players';
        } else {
          totalScoresGrid.className = 'total-scores-grid';
        }
        
        // เพิ่มการ์ดคะแนนรวมใหม่
        playerScores.forEach((player, index) => {
          const scoreCard = document.createElement('div');
          scoreCard.className = 'total-score-card';
          
          const nameSpan = document.createElement('div');
          nameSpan.className = 'total-score-name';
          nameSpan.textContent = player.name;
          
          const scoreSpan = document.createElement('div');
          scoreSpan.className = 'total-score-value';
          scoreSpan.textContent = player.score;
          
          scoreCard.appendChild(nameSpan);
          scoreCard.appendChild(scoreSpan);
          totalScoresGrid.appendChild(scoreCard);
        });
        
        // แสดงป๊อปอัพ
        resetModal.style.display = 'flex';
        resetModal.classList.remove('active');
        void resetModal.offsetWidth;
        resetModal.classList.add('active');
      }

      // ==============================
      // ฟังก์ชันใหม่สำหรับเอฟเฟกต์สีชื่อผู้เล่น
      // ==============================

      // ฟังก์ชันสำหรับอัพเดทสีชื่อผู้เล่นตามคะแนนล่าสุด
      function updatePlayerHeaderColors() {
          const playerHeaders = document.querySelectorAll('#player-headers th.player-header');
          
          // หาวงล้อล่าสุดที่มีคะแนน (ไม่ใช่แค่รอบที่ยังไม่สมบูรณ์)
          let latestRoundWithScores = -1;
          for (let i = rounds.length - 1; i >= 0; i--) {
              if (rounds[i].scores.some(score => score !== null)) {
                  latestRoundWithScores = i;
                  break;
              }
          }
          
          // ถ้าไม่มีรอบที่มีคะแนน ให้รีเซ็ตสีทั้งหมด
          if (latestRoundWithScores === -1) {
              playerHeaders.forEach(header => {
                  header.style.color = ''; // รีเซ็ตเป็นสีเดิม
              });
              return;
          }
          
          const latestRound = rounds[latestRoundWithScores];
          const scores = latestRound.scores;
          
          // หาคะแนนสูงสุดในรอบล่าสุด (เฉพาะคะแนนที่ไม่ใช่ null)
          const validScores = scores.filter(score => score !== null);
          if (validScores.length === 0) return;
          
          const maxScore = Math.max(...validScores);
          
          // อัพเดทสีชื่อผู้เล่นแต่ละคน
          playerHeaders.forEach((header, index) => {
              const score = scores[index];
              
              // รีเซ็ตสไตล์ก่อน
              header.style.color = '';
              
              if (score !== null) {
                  if (score === maxScore && maxScore > 0) {
                      // คะแนนสูงสุด: สีขาว เงาน้ำเงิน
                      header.style.color = '#fff';
                      header.style.textShadow = '0 2px 4px rgba(30, 143, 255)';
                  } else if (score === 0) {
                      // คะแนน 0: สีขาว เงาแดง
                      header.style.color = '#fff';
                      header.style.textShadow = '0 2px 4px rgba(255, 56, 56)';
                  }
              }
          });
      }

      // ==============================
      // ฟังก์ชันใหม่สำหรับเอฟเฟกต์หัวคอลัมน์ตามจำนวนแถวที่กรอกครบ
      // ==============================

      // ฟังก์ชันสำหรับอัพเดทเอฟเฟกต์หัวคอลัมน์ตามจำนวนแถวที่กรอกครบ
      function updateRoundHeaderEffects() {
          const roundCells = document.querySelectorAll('.round-header.round-col');
          
        if (roundCells.length === 0) return;
        
        // นับจำนวนแถวที่กรอกครบแล้ว
        let completedRounds = 0;
        for (let i = 0; i < rounds.length; i++) {
            if (isRoundComplete(i)) {
                completedRounds++;
            } else {
                break; // หยุดนับเมื่อเจอแถวแรกที่ยังไม่สมบูรณ์
            }
        }
        
        // รีเซ็ตสไตล์ทั้งหมดก่อน
        roundCells.forEach(cell => {
            cell.style.color = '';
            cell.style.textShadow = '';
            cell.classList.remove('fire-glow-effect');
        });
        
        // ตั้งค่าเอฟเฟกต์สำหรับหัวคอลัมน์ตามจำนวนแถวที่กรอกครบ
        // โดยเริ่มจากแถวที่ 2 (index 1) เมื่อเริ่มเกม
        const targetRowIndex = completedRounds + 1; // แถวที่จะแสดงเอฟเฟกต์
        
        if (targetRowIndex < roundCells.length) {
            const targetCell = roundCells[targetRowIndex];
            targetCell.style.color = '#fff';
            
            // เอฟเฟกต์ FX36 – Fire Glow (หลายชั้น)
            targetCell.style.textShadow = `
                0 0 5px #ffaa00,
                0 0 10px #ff8800,
                0 0 15px #ff6600,
                0 0 20px #ff4400,
                0 0 25px #ff2200,
                0 0 30px #ff0000,
                0 0 40px #ff5500,
                0 0 50px #ffaa00
            `;
            
            // เพิ่มคลาสสำหรับเอฟเฟกต์ไฟแบบไดนามิก
            targetCell.classList.add('fire-glow-effect');
        }
      }

      // ฟังก์ชันตรวจสอบว่ารอบสมบูรณ์หรือไม่
      function isRoundComplete(roundIndex) { 
          if (roundIndex >= rounds.length || roundIndex < 0) return false; 
          return rounds[roundIndex].scores.every(score => score !== null); 
      }

      function initialize(){
        const last = loadGameFromStorage();
        const prefillNames = last?.players?.length ? last.players : [];
        const base = Math.max(4, prefillNames.length || 4);
        for(let i=0;i<base;i++) addPlayerInput(false, prefillNames[i] || '');
        updateStartButtonState();
        startGameBtn.textContent = 'เริ่มเกมส์ใหม่';
        startDatetimeEl.textContent = '';
        updateChipsUsedState();

        // ตั้งค่าช่อง NINGONG Panel เป็น readOnly
        document.getElementById('ningong-num').readOnly = true;
        document.getElementById('ningong-text').readOnly = true;

        // 4) เรียกใช้งานทันทีเมื่อเปิดหน้าเกม
        setTimeout(() => {
          showNewPopup();
        }, 400);   // ดีเลย์นิดหน่อยให้ UI โหลดก่อน

        // เพิ่มการคลิกที่วันที่เพื่อเปิดตัวนับถอยหลัง
        startDatetimeEl.addEventListener('click', () => {
          document.getElementById('loop-countdown-overlay').style.display = 'flex';
        });
      }

      function updateChipsUsedState(){
        const existing = new Set(
          Array.from(playerInputsContainer.querySelectorAll('input'))
               .map(i=>norm(i.value))
               .filter(Boolean)
        );
        document.querySelectorAll('#quick-add-chips .chip').forEach(chip=>{
          const name = norm(chip.getAttribute('data-name') || '');
          if (!name) return;
          if (existing.has(name)) chip.classList.add('used');
          else chip.classList.remove('used');
        });
      }

      function validateAllInputs(){
        const inputs = playerInputsContainer.querySelectorAll('input');
        const countBy = {};
        inputs.forEach(i=>{
          const u = norm(i.value);
          if (u) countBy[u] = (countBy[u]||0)+1;
        });
        inputs.forEach(i=>{
          const val = i.value.trim();
          const not3 = val!=='' && !hasThreeEnglish(val);
          const dup  = norm(val) && countBy[norm(val)]>1;
          i.classList.toggle('input-error', not3 || dup);
        });
      }

      function addPlayerInput(focus=false, initialValue=''){
        if (players.length >= 6) return null;
        const index = players.length;
        const row = document.createElement('div');
        row.className = 'player-input';
        row.innerHTML = `
          <div class="input-wrapper">
            <input type="text" id="player-${index}" class="input-name" placeholder="ชื่อผู้เล่น ${index+1}" data-index="${index}" value="${initialValue}">
            <button class="clear-btn" data-index="${index}">ลบ</button>
          </div>
        `;
        playerInputsContainer.appendChild(row);

        const inputEl = row.querySelector('input');
        const clearBtn = row.querySelector('.clear-btn');

        // แสดงปุ่มลบเมื่อมีข้อความ หรือเมื่อมีช่องมากกว่า 4 ช่อง (ช่องที่ 5, 6)
        const shouldShowClearBtn = initialValue.length > 0 || players.length >= 4;
        clearBtn.style.display = shouldShowClearBtn ? "block" : "none";

        clearBtn.addEventListener('click', function(){
          const idx = parseInt(this.getAttribute('data-index'));
          const inp = playerInputsContainer.querySelector(`input[data-index="${idx}"]`);
          if (!inp) return;
          
          // ถ้ามีข้อความในช่อง ให้ล้างข้อความ
          if (inp.value.trim() !== ''){
            inp.value = '';
            players[idx] = '';
            inp.classList.remove('input-error');
            clearBtn.style.display = (players.length > 4) ? "block" : "none";
            inp.focus();
            updateStartButtonState();
            updateChipsUsedState();
          } else {
            // ถ้าช่องว่าง ให้ลบช่อง (เฉพาะเมื่อมีช่องมากกว่า 4 ช่อง)
            if (players.length > 4) {
              removePlayerInput(idx);
            } else {
              alert('ต้องมีผู้เล่นอย่างน้อย 4 คน');
            }
          }
        });

        inputEl.addEventListener('input', function() {
          let val = this.value;

          // แปลงเป็นตัวพิมพ์ใหญ่
          val = val.toUpperCase();

          // ล้างอักขระผิดกฎ
          let cleaned = "";
          for (let i = 0; i < val.length; i++) {
            let char = val[i];

            if (i < 3) {
              if (/^[A-Z]$/.test(char)) cleaned += char;
            } else {
              if (/^[A-Z0-9]$/.test(char)) cleaned += char;
            }
          }

          this.value = cleaned;

          const idx = parseInt(inputEl.getAttribute('data-index'));
          players[idx] = cleaned;
          
          // แสดงปุ่มลบเมื่อมีข้อความ หรือเมื่อมีช่องมากกว่า 4 ช่อง
          clearBtn.style.display = (cleaned.length > 0 || players.length > 4) ? "block" : "none";
          
          validateAllInputs();
          updateStartButtonState();
          updateChipsUsedState();
        });

        inputEl.addEventListener('keydown', (e) => {
          if (e.key === 'Enter'){
            e.preventDefault();
            const idx = parseInt(inputEl.getAttribute('data-index'));
            const next = playerInputsContainer.querySelector(`input[data-index="${idx+1}"]`);
            if (next){ next.focus(); next.select?.(); }
            else if (players.length < 6){ addPlayerInput(true); }
          }
        });

        players.push(initialValue);
        playerCountElement.textContent = players.length;
        validateAllInputs();
        updateStartButtonState();
        updateChipsUsedState();

        // อัพเดทการแสดงปุ่มลบในช่องอื่นๆ เมื่อเพิ่มช่องใหม่
        updateClearButtonsVisibility();

        if (focus){ inputEl.focus(); }
        return inputEl;
      }

      function updateClearButtonsVisibility() {
        const inputs = playerInputsContainer.querySelectorAll('input');
        const clearBtns = playerInputsContainer.querySelectorAll('.clear-btn');
        
        // ถ้ามีช่องมากกว่า 4 ช่อง ให้แสดงปุ่มลบในทุกช่อง
        const shouldShowAll = players.length > 4;
        
        inputs.forEach((input, idx) => {
          const clearBtn = clearBtns[idx];
          const hasText = input.value.trim().length > 0;
          clearBtn.style.display = (hasText || shouldShowAll) ? "block" : "none";
        });
      }

      function removePlayerInput(index){
        if (players.length <= 4){ alert('ต้องมีผู้เล่นอย่างน้อย 4 คน'); return; }
        const rows = playerInputsContainer.querySelectorAll('.player-input');
        if (rows[index]) rows[index].remove();
        players.splice(index,1);

        const remain = playerInputsContainer.querySelectorAll('.player-input');
        remain.forEach((row, idx) => {
          const input = row.querySelector('input');
          const btn = row.querySelector('.clear-btn');
          input.setAttribute('data-index', idx);
          input.id = `player-${idx}`;
          input.placeholder = `ชื่อผู้เล่น ${idx+1}`;
          btn.setAttribute('data-index', idx);
        });

        playerCountElement.textContent = players.length;
        validateAllInputs();
        updateStartButtonState();
        updateChipsUsedState();
        
        // อัพเดทการแสดงปุ่มลบในช่องอื่นๆ เมื่อลบช่อง
        updateClearButtonsVisibility();
      }

      function updateStartButtonState(){
        const inputs = playerInputsContainer.querySelectorAll('input');
        const names = [];
        let allValid = true;

        const countBy = {};
        inputs.forEach(i=>{
          const v = i.value.trim();
          if (v) {
            names.push(v);
            if (!hasThreeEnglish(v)) allValid = false;
            const u = norm(v);
            countBy[u] = (countBy[u]||0)+1;
          }
        });
        const hasDup = Object.values(countBy).some(c=>c>1);
        const canStart = !hasDup && allValid && names.length >= 4 && names.length <= 6;
        
        if (canStart) {
          startGameBtn.disabled = false;
          startGameBtn.classList.add('enabled');
        } else {
          startGameBtn.disabled = true;
          startGameBtn.classList.remove('enabled');
        }
        
        startGameBtn.textContent = 'เริ่มเกมส์ใหม่';
      }

      quickAddChips.addEventListener('click', (e) => {
        const btn = e.target.closest('.chip'); if (!btn) return;
        const name = norm(btn.getAttribute('data-name') || '');
        if (!name) return;

        const existing = Array.from(playerInputsContainer.querySelectorAll('input'))
                              .map(i=>norm(i.value))
                              .filter(Boolean);

        if (existing.includes(name)){
          btn.classList.add('used');
          return;
        }

        const inputs = playerInputsContainer.querySelectorAll('input');
        let target = null;
        for (const input of inputs){ if (input.value.trim() === '') { target = input; break; } }
        if (!target){
          if (players.length >= 6) return;
          target = addPlayerInput(true);
        }
        target.value = name;
        target.dispatchEvent(new Event('input', {bubbles:true}));
        btn.classList.add('used');
        const idx = parseInt(target.getAttribute('data-index'));
        playerInputsContainer.querySelector(`input[data-index="${idx+1}"]`)?.focus();
        updateChipsUsedState();
      });

      function pad2(n){return n.toString().padStart(2,'0')}
      function formatStartDateTimeTH_HTML(d){
        const monthsTH=["ม.ค.","ก.พ.","มี.ค.","เม.ย.","พ.ค.","มิ.ย.","ก.ค.","ส.ค.","ก.ย.","ต.ค.","พ.ย.","ธ.ค."];
        const weekdaysTH=["อาทิตย์","จันทร์","อังคาร","พุธ","พฤหัสบดี","ศุกร์","เสาร์"];
        const HH=pad2(d.getHours()),MM=pad2(d.getMinutes()),DD=pad2(d.getDate());
        const MMM=monthsTH[d.getMonth()],YYYY=d.getFullYear(),WD=weekdaysTH[d.getDay()];
        const SEP_TIME='    ', SEP_WD_DD='  ';
        return `${HH}:${MM}${SEP_TIME}${WD}${SEP_WD_DD}${DD} ${MMM} ${YYYY}`;
      }

      function startGame(){
        startDatetimeEl.innerHTML = formatStartDateTimeTH_HTML(new Date());
        const inputs = playerInputsContainer.querySelectorAll('input');
        const upperNames = Array.from(inputs).map(i => i.value.trim())
          .filter(n => n !== '' && hasThreeEnglish(n)).map(n => n.toUpperCase());

        const setU = new Set(upperNames);
        if (setU.size !== upperNames.length){ alert('ห้ามมีชื่อผู้เล่นซ้ำกัน'); return; }
        if (upperNames.length < 4 || upperNames.length > 6) return;

        players = upperNames;

        rounds = [];
        for (let i=0;i<20;i++) rounds.push(createNewRound());

        paused=false; elapsed=0; timerStatus.style.display='none'; startTimer(true);

        renderGameTable(); updateRemoveRoundBtn();
        saveGameToStorage();

        // เพิ่มการรีเซ็ตสถานะป้ายเมื่อเริ่มเกมใหม่
        resetBadgeState();
        
        // กระตุ้นป้ายยกที่ 1 เมื่อเริ่มเกม
        setTimeout(() => {
          triggerRoundBadge(1);
        }, 500);

        setupPage.classList.remove('active'); 
        gamePage.classList.add('active');
      }

      function startTimer(reset=false){
        if (reset){ clearInterval(timerInterval); }
        startTime = Date.now() - elapsed;
        if (timerInterval) clearInterval(timerInterval);
        timerInterval = setInterval(updateTimerUI, 1000);
        paused = false;
        timerStatus.style.display = 'none';
      }
      
      function updateTimerUI(){
        // ถ้ากำลังแสดงป้ายรอบ ไม่ต้องอัพเดทนาฬิกา
        if (isShowingBadge) return;
        
        const diff = Date.now() - startTime;
        const h = Math.floor(diff/3600000);
        const m = Math.floor((diff%3600000)/60000);
        const s = Math.floor((diff%60000)/1000);
        timerElement.textContent = `${pad(h)}:${pad(m)}:${pad(s)}`;
      }
      
      function pauseTimer(){ 
        if (timerInterval){ 
          clearInterval(timerInterval); 
          timerInterval = null; 
        } 
        elapsed = Date.now()-startTime; 
        paused=true; 
        timerStatus.style.display='inline-flex'; 
      }
      
      function resumeTimer(){ 
        paused=false; 
        timerStatus.style.display='none'; 
        startTimer(); 
      }
      
      timerContainer.addEventListener('dblclick', () => { 
        if (paused) resumeTimer(); 
        else pauseTimer(); 
      });

      function checkAndAutoStopTimer(){ 
        // ตรวจสอบว่าทุกช่องคะแนนถูกกรอกครบแล้ว
        if (!paused && timerInterval && allScoresFilled()){ 
          pauseTimer(); 
        }
      }

      function createNewRound(){ return { scores:Array(players.length).fill(null), order:[] }; }
      function getMaxScore(roundIndex){ const valid = rounds[roundIndex].scores.filter(s => s !== null); return valid.length ? Math.max(...valid) : 0; }

      function buildZeroStreakFlags(){
        const flags = Array.from({length:rounds.length},()=>Array(players.length).fill(false));
        for (let p=0;p<players.length;p++){
          let runStart = null;
          for (let r=0;r<=rounds.length;r++){
            const s = (r<rounds.length)? rounds[r].scores[p] : null;
            if (r<rounds.length && s===0){ if(runStart===null) runStart=r; }
            else {
              if (runStart!==null){
                const end=r-1, len=end-runStart+1;
                if (len>=3) for (let k=runStart;k<=end;k++) flags[k][p]=true;
                runStart=null;
              }
            }
          }
        }
        return flags;
      }

      function buildMaxStreakFlags(){
        const isMax = Array.from({length:rounds.length},()=>Array(players.length).fill(false));
        for (let r=0;r<rounds.length;r++){
          const mx = getMaxScore(r);
          for (let p=0;p<players.length;p++){
            const s = rounds[r].scores[p];
            if (s!==null && s===mx && mx>0) isMax[r][p]=true;
          }
        }
        const flags = Array.from({length:rounds.length},()=>Array(players.length).fill(false));
        for (let p=0;p<players.length;p++){
          let runStart=null;
          for (let r=0;r<=rounds.length;r++){
            const ok = (r<rounds.length)? isMax[r][p] : false;
            if (ok){ if(runStart===null) runStart=r; }
            else{
              if (runStart!==null){
                const end=r-1,len=end-runStart+1;
                if (len>=3) for (let k=runStart;k<=end;k++) flags[k][p]=true;
                runStart=null;
              }
            }
          }
        }
        return flags;
      }

      function autoFillRoundScores(roundIndex) {
        if (roundIndex > 0 && !isRoundComplete(roundIndex - 1)) {
          alert('กรุณากรอกคะแนนในแถวก่อนหน้าให้ครบก่อน');
          return;
        }
        
        const currentRound = rounds[roundIndex];
        const prevRound = roundIndex > 0 ? rounds[roundIndex - 1] : null;
        
        if (!prevRound || prevRound.order.length === 0) {
          const availablePlayers = players.map((_, idx) => idx)
            .filter(idx => currentRound.scores[idx] === null);
          const shuffled = [...availablePlayers].sort(() => Math.random() - 0.5);
          shuffled.forEach((playerIdx, orderIdx) => {
            currentRound.scores[playerIdx] = scoreForOrder(players.length, orderIdx);
          });
          currentRound.order = shuffled;
        } else {
          currentRound.order = [...prevRound.order];
          currentRound.order.forEach((playerIdx, orderIdx) => {
            currentRound.scores[playerIdx] = scoreForOrder(players.length, orderIdx);
          });
        }
        
        renderGameTable();
        checkAndAutoStopTimer();
      }

      function renderGameTable(){
        playerHeaders.innerHTML = '<th class="round-header round-col">รอบ</th>';
        players.forEach((name, index) => {
          const th = document.createElement('th');
          th.className = 'player-header';
          th.textContent = name || '-';
          
          // สร้างป้ายผู้เล่น
          const notice = document.createElement('div');
          notice.className = 'player-notice';
          
          // ตั้งค่าป้ายตามชื่อผู้เล่น (เฉพาะช่วงแรก)
          if (!hasAnyScore()) {
            // ตั้งค่าป้ายตามระบบจัดอันดับใหม่
            notice.textContent = '';
            notice.className = 'player-notice badge-none';
          } else {
            // ช่วงที่ 2: ตัวเลขจะถูกอัพเดทโดย updateAllPlayerBadges()
            notice.textContent = '';
            notice.className = 'player-notice empty';
          }
          
          th.appendChild(notice);
          playerHeaders.appendChild(th);
        });

        scoreBody.innerHTML = '';
        const zeroFlags = buildZeroStreakFlags();
        const maxFlags  = buildMaxStreakFlags();

        rounds.forEach((round, rIdx) => {
          const tr = document.createElement('tr');

          const roundCell = document.createElement('td');
          roundCell.className = 'round-header round-col';
          roundCell.textContent = rIdx + 1;
          
          roundCell.addEventListener('dblclick', () => {
            autoFillRoundScores(rIdx);
          });
          tr.appendChild(roundCell);

          const roundMax = getMaxScore(rIdx);

          round.scores.forEach((score, pIdx) => {
            const td = document.createElement('td');
            td.className = 'score-cell';

            const isPreviousRoundComplete = rIdx === 0 || isRoundComplete(rIdx - 1);
            if (!isRoundComplete(rIdx) && !isPreviousRoundComplete && rIdx > 0) {
              td.classList.add('disabled');
            } else {
              td.addEventListener('click', () => { 
                if (round.scores[pIdx] === null && isPreviousRoundComplete){ 
                  selectScore(rIdx, pIdx); 
                }
              });
            }

            td.addEventListener('dblclick', () => { if (round.scores[pIdx] !== null){ deleteScore(rIdx, pIdx); }});

            if (score !== null){
              td.textContent = score;
              td.classList.add('used');
              if (score === 0) td.classList.add('zero');
              if (score === roundMax) td.classList.add('max-score');
              if (zeroFlags[rIdx][pIdx]) td.classList.add('zero-streak');
              if (maxFlags[rIdx][pIdx])  td.classList.add('max-streak');
            }
            tr.appendChild(td);
          });

          scoreBody.appendChild(tr);
        });

        // อัพเดทเอฟเฟกต์หัวคอลัมน์ตามจำนวนแถวที่กรอกครบ
        updateRoundHeaderEffects();
        
        // อัพเดทสีชื่อผู้เล่นตามคะแนนล่าสุด
        updatePlayerHeaderColors();
        
        // อัพเดทป้ายผู้เล่นทั้งหมด
        updateAllPlayerBadges();
        
        // อัพเดท NINGONG Panel
        updateNingongPanel();
        
        // อัพเดทเหรียญและดาว
        updateMedalAndStarBadges();
        
        renderSummary();
        
        // อัพเดทสีปุ่มบันทึกและรีเซ็ต
        updateButtonColors();
        
        // ตรวจสอบและหยุดจับเวลาหากทุกช่องครบ
        checkAndAutoStopTimer();
        
        // เพิ่มการตรวจสอบป้ายรอบอัตโนมัติ
        autoCheckRoundBadge();
        
        saveGameToStorage();
        setTimeout(fixTableHeaders, 0);
      }

      function scoreForOrder(playersCount, ordIdx){
        const top = playersCount - 1;
        const score = top - ordIdx;
        return score >= 0 ? score : 0;
      }

      function selectScore(roundIndex, playerIndex){
        const round = rounds[roundIndex];
        const playersCount = players.length;
        const selectionOrder = round.order.length;
        const score = scoreForOrder(playersCount, selectionOrder);
        round.scores[playerIndex] = score;
        round.order.push(playerIndex);
        
        renderGameTable();
        checkAndAutoStopTimer();
        
        // อัพเดทสีชื่อผู้เล่น
        updatePlayerHeaderColors();
        
        // อัพเดทเอฟเฟกต์หัวคอลัมน์
        updateRoundHeaderEffects();
      }

      function deleteScore(roundIndex, playerIndex){
        const round = rounds[roundIndex];
        const pos = round.order.indexOf(playerIndex);
        if (pos > -1) round.order.splice(pos,1);
        round.scores[playerIndex] = null;
        recalcRoundScores(round);
        
        renderGameTable();
        checkAndAutoStopTimer();
        
        // อัพเดทสีชื่อผู้เล่น
        updatePlayerHeaderColors();
        
        // อัพเดทเอฟเฟกต์หัวคอลัมน์
        updateRoundHeaderEffects();
      }

      function recalcRoundScores(round){
        const playersCount = players.length;
        round.order.forEach((pIdx, ordIdx) => {
          round.scores[pIdx] = scoreForOrder(players.length, ordIdx);
        });
      }

      function renderSummary(){
        scoreFooter.innerHTML = '';

        const maxCountRow = document.createElement('tr');
        maxCountRow.className = 'summary summary-max';
        maxCountRow.innerHTML = '<td class="round-header round-col">ราชา</td>';

        const zeroCountRow = document.createElement('tr');
        zeroCountRow.className = 'summary summary-zero';
        zeroCountRow.innerHTML = '<td class="round-header round-col">คนใช้</td>';

        const totalRow = document.createElement('tr');
        totalRow.className = 'summary summary-total';
        totalRow.innerHTML = '<td class="round-header round-col">รวม</td>';

        const totals = Array(players.length).fill(0);
        const zeroCounts = Array(players.length).fill(0);
        const maxCounts  = Array(players.length).fill(0);

        rounds.forEach((round, rIdx) => {
          const roundMax = getMaxScore(rIdx);
          round.scores.forEach((s, i) => {
            if (s !== null){
              totals[i] += s;
              if (s === 0) zeroCounts[i]++;
              if (s === roundMax) maxCounts[i]++;
            }
          });
        });

        const maxTotal = Math.max(...totals);
        const minTotal = Math.min(...totals);

        maxCounts.forEach(c => {
          const td = document.createElement('td');
          td.textContent = c;
          td.style.fontWeight = 'bold';
          td.classList.add('max-count-cell');
          maxCountRow.appendChild(td);
        });

        zeroCounts.forEach(c => {
          const td = document.createElement('td');
          td.textContent = c;
          td.style.fontWeight = 'bold';
          td.classList.add('zero-count-cell');
          zeroCountRow.appendChild(td);
        });

        totals.forEach(t => {
          const td = document.createElement('td');
          td.textContent = t;
          td.style.fontWeight = 'bold';
          if (t === maxTotal) td.classList.add('total-max-cell');
          if (t === minTotal) td.classList.add('total-min-cell');
          totalRow.appendChild(td);
        });

        scoreFooter.appendChild(maxCountRow);
        scoreFooter.appendChild(zeroCountRow);
        scoreFooter.appendChild(totalRow);
      }

      function updateRemoveRoundBtn(){ removeRoundBtn.style.display = (rounds.length > 20) ? 'inline-block' : 'none'; }
      
      function addNewRound(){ 
        rounds.push(createNewRound()); 
        renderGameTable(); 
        updateRemoveRoundBtn(); 
        
        // เริ่มจับเวลาต่อเมื่อเพิ่มรอบใหม่
        if (paused) {
          resumeTimer();
        }
        
        setTimeout(() => { 
          const cont = document.querySelector('.table-container'); 
          cont.scrollTop = cont.scrollHeight; 
        }, 60); 
        
        // อัพเดทเอฟเฟกต์หัวคอลัมน์
        updateRoundHeaderEffects();
        
        // กระตุ้นป้ายรอบใหม่
        triggerRoundBadge(rounds.length);
      }
      
      function removeLastRound(){ 
        if (rounds.length <= 20) return; 
        rounds.pop(); 
        renderGameTable(); 
        updateRemoveRoundBtn(); 
      }

      function resetGame(){ 
        showResetRankings();
      }

      function saveTableAsImage() {
        saveImageBtn.textContent = 'กำลังสร้างภาพ...';
        saveImageBtn.disabled = true;

        const tempContainer = document.createElement('div');
        tempContainer.style.position = 'fixed';
        tempContainer.style.left = '-9999px';
        tempContainer.style.top = '0';
        tempContainer.style.width = '1400px';
        tempContainer.style.background = '#fff';
        tempContainer.style.padding = '25px';
        tempContainer.style.borderRadius = '15px';
        tempContainer.style.boxShadow = '0 10px 30px rgba(0,0,0,.2)';
        tempContainer.classList.add('image-export');

        const headerRow = document.querySelector('.header-row').cloneNode(true);
        tempContainer.appendChild(headerRow);

        // สร้างแถว timer-row ใหม่สำหรับ export
        const timerRow = document.createElement('div');
        timerRow.className = 'timer-row';
        timerRow.style.cssText = `
          position: sticky;
          top: 0;
          z-index: 50;
          display: flex;
          justify-content: space-between;
          align-items: center;
          gap: 10px;
          padding-top: 10px;
          background: #fff;
          margin-bottom: 10px;
        `;

        // เพิ่ม NINGONG Panel ด้านซ้าย (เหมือนในหน้าเกมจริง)
        const ningongPanel = document.createElement('div');
        ningongPanel.className = 'ningong-panel';
        ningongPanel.style.cssText = `
          display: flex;
          align-items: center;
          gap: 8px;
          background: transparent;
          font-family: 'Orbitron', sans-serif;
          padding: 0 !important;
        `;
        
        ningongPanel.innerHTML = `
          <h3 class="ningong-title" style="
            margin: 0;
            color: #2c3e50;
            font-size: 1rem;
            font-weight: 800;
            font-family: 'Orbitron', sans-serif;
            white-space: nowrap;
            text-shadow: 0 1.5px 2px rgba(0,0,0,0.35);
          ">NINGONG</h3>
          <div class="ningong-fields" style="
            display: flex;
            align-items: center;
            gap: 8px;
          ">
            <input class="ningong-input" type="text" maxlength="2" inputmode="numeric" placeholder="" style="
              background: transparent;
              border: none;
              outline: none;
              text-align: left;
              font-weight: 800;
              color: #2c3e50;
              font-family: 'Orbitron', sans-serif;
              padding: 8px 2px !important;
              margin: 0 !important;
              border-radius: 0;
              font-size: 16px;
              height: 40px;
              box-sizing: border-box;
              text-shadow: 0 1.5px 2px rgba(0,0,0,0.35);
              width: 30px !important;
              text-align: center;
            " value="${document.getElementById('ningong-num').value}">
            <input class="ningong-input" type="text" maxlength="30" placeholder="" style="
              background: transparent;
              border: none;
              outline: none;
              text-align: left;
              font-weight: 800;
              color: #2c3e50;
              font-family: 'Orbitron', sans-serif;
              padding: 8px 2px !important;
              margin: 0 !important;
              border-radius: 0;
              font-size: 16px;
              height: 40px;
              box-sizing: border-box;
              text-shadow: 0 1.5px 2px rgba(0,0,0,0.35);
              width: 180px !important;
            " value="${document.getElementById('ningong-text').value}">
          </div>
        `;
        
        timerRow.appendChild(ningongPanel);

        // เพิ่มนาฬิกาจับเวลาด้านขวา (ตำแหน่งเดิม)
        const timerContainer = document.querySelector('.timer-container').cloneNode(true);
        timerRow.appendChild(timerContainer);
        
        tempContainer.appendChild(timerRow);

        const tableContainer = document.querySelector('.table-container').cloneNode(true);
        tableContainer.style.maxHeight = 'none';
        tableContainer.style.overflow = 'visible';

        // 1) ลบป้ายผู้เล่นบนหัวทุกแบบออกทั้งหมดในการ export image
        tableContainer.querySelectorAll('.player-notice').forEach(n => n.remove());

        const fixSticky = (root) => {
            root.querySelectorAll('thead th').forEach(th => {
                th.style.position = 'static'; 
                th.style.top = 'auto'; 
                th.style.zIndex = 'auto'; 
                th.style.boxShadow = 'none'; 
                th.style.background = '#2c3e50'; 
                th.style.color = '#fff';
            });
            root.querySelectorAll('.round-header').forEach(td => {
                td.style.position = 'static'; 
                td.style.left = 'auto'; 
                td.style.zIndex = 'auto'; 
                td.style.boxShadow = 'none';
            });
            root.querySelectorAll('tfoot tr').forEach(tr => {
                tr.style.position = 'static'; 
                tr.style.bottom = 'auto'; 
                tr.style.zIndex = 'auto';
            });
        };
        fixSticky(tableContainer);

        tempContainer.appendChild(tableContainer);
        document.body.appendChild(tempContainer);

        html2canvas(tempContainer, {
            scale: 2, 
            useCORS: true, 
            scrollX: 0, 
            scrollY: 0,
            width: tempContainer.scrollWidth, 
            height: tempContainer.scrollHeight,
            backgroundColor: '#ffffff'
        }).then(canvas => {
            const previewWindow = window.open('', '_blank', 'width=1200,height=800,scrollbars=yes');
            const date = new Date();
            const pad = n => n.toString().padStart(2,'0');
            const dateStr = `${date.getFullYear()}${pad(date.getMonth()+1)}${pad(date.getDate())}_${pad(date.getHours())}${pad(date.getMinutes())}`;
            
            previewWindow.document.write(`
                <!DOCTYPE html>
                <html>
                <head>
                    <title>ผลคะแนน</title>
                    <style>
                        body { 
                            font-family: Arial, sans-serif; 
                            margin: 20px; 
                            background: #f5f5f5; 
                            text-align: center; 
                        }
                        .preview-container { 
                            max-width: 100%; 
                            margin: 0 auto; 
                            background: white; 
                            padding: 20px; 
                            border-radius: 10px; 
                            box-shadow: 0 0 10px rgba(0,0,0,0.1); 
                        }
                        .preview-title { 
                            color: #2c3e50; 
                            margin-bottom: 20px; 
                        }
                        .preview-image { 
                            max-width: 100%; 
                            height: auto; 
                            border: 1px solid #ddd; 
                            border-radius: 5px; 
                        }
                        .preview-actions { 
                            margin-top: 20px; 
                        }
                        .btn-close, .btn-download { 
                            color: white; 
                            border: none; 
                            padding: 10px 20px; 
                            border-radius: 50px; 
                            cursor: pointer; 
                            margin: 0 10px; 
                            font-size: 16px; 
                        }
                        .btn-close { background: #95a5a6; }
                        .btn-close:hover { background: #7f8c8d; }
                        .btn-download { background: #3498db; }
                        .btn-download:hover { background: #2980b9; }
                    </style>
                </head>
                <body>
                    <div class="preview-container">
                        <h1 class="preview-title">ผลคะแนน</h1>
                        <img src="${canvas.toDataURL('image/png')}" class="preview-image" alt="ตารางคะแนน">
                        <div class="preview-actions">
                            <button class="btn-close" onclick="window.close()">ปิดหน้าต่าง</button>
                            <button class="btn-download" onclick="downloadImage()">บันทึกรูปภาพ</button>
                        </div>
                    </div>
                    <script>
                        function downloadImage() {
                            const link = document.createElement('a');
                            link.download = 'ตารางคะแนน-${dateStr}.png';
                            link.href = '${canvas.toDataURL('image/png')}';
                            link.click();
                        }
                    <\/script>
                </body>
                </html>
            `);
            previewWindow.document.close();

            document.body.removeChild(tempContainer);
            saveImageBtn.textContent = 'ผลคะแนล';
            saveImageBtn.disabled = false;
        }).catch(error => {
            console.error('เกิดข้อผิดพลาดในการสร้างภาพ:', error);
            alert('เกิดข้อผิดพลาดในการสร้างภาพ กรุณาลองอีกครั้ง');
            document.body.removeChild(tempContainer);
            saveImageBtn.textContent = 'ผลคะแนน';
            saveImageBtn.disabled = false;
        });
      }

      addPlayerBtn.addEventListener('click', () => addPlayerInput(true));
      startGameBtn.addEventListener('click', startGame);
      newRoundBtn.addEventListener('click', addNewRound);
      removeRoundBtn.addEventListener('click', removeLastRound);
      saveImageBtn.addEventListener('click', saveTableAsImage);
      resetGameBtn.addEventListener('click', resetGame);

      resetCancelBtn?.addEventListener('click', () => { 
        resetModal.style.display = 'none'; 
        resetModal.classList.remove('active');
      });
      
      resetModal.addEventListener('click', (e) => { 
        if (e.target === resetModal) {
          resetModal.style.display = 'none'; 
          resetModal.classList.remove('active');
        }
      });

      resetClearBtn.addEventListener('click', () => {
        if (gamePage.classList.contains('active')) {
          rounds.forEach(round => { round.scores.fill(null); round.order = []; });

          clearInterval(timerInterval);
          timerInterval = null;
          elapsed = 0;
          paused = false;
          timerElement.textContent = '00:00:00';
          timerStatus.style.display = 'none';
          startDatetimeEl.innerHTML = formatStartDateTimeTH_HTML(new Date());
          startTimer(true);

          renderGameTable();
          saveGameToStorage();
        } else {
          playerInputsContainer.innerHTML = '';
          players = [];
          for (let i = 0; i < 4; i++) { addPlayerInput(false, ''); }
          updateStartButtonState();
          updateChipsUsedState();
        }
        alert('ล้างข้อมูลเรียบร้อย');
        resetModal.style.display = 'none';
        resetModal.classList.remove('active');
      });

      resetBackBtn.addEventListener('click', () => {
        localStorage.removeItem('ningongGameData');
        players = [];
        rounds = [];
        elapsed = 0;
        paused = false;
        clearInterval(timerInterval);
        timerInterval = null;
        timerElement.textContent = '00:00:00';
        timerStatus.style.display = 'none';
        gamePage.classList.remove('active');
        setupPage.classList.add('active');
        playerInputsContainer.innerHTML = '';
        for (let i = 0; i < 4; i++) { addPlayerInput(false, ''); }
        updateStartButtonState();
        updateChipsUsedState();
        
        // เพิ่มการรีเซ็ตสถานะป้าย
        resetBadgeState();
        
        resetModal.style.display = 'none';
        resetModal.classList.remove('active');
      });

      initialize();
      setTimeout(fixTableHeaders, 100);
    });
  </script>

  <!-- สคริปต์นับถอยหลังวน -->
  <script>
  (function(){
    const root = document.getElementById('loop-countdown');
    if (!root) return;

    const overlay = document.getElementById('loop-countdown-overlay');
    const modal = document.querySelector('.loop-countdown-modal');

    const $ = (id)=>document.getElementById(id);
    const timeEl = $("time");
    const cyclesEl = $("cycles");
    const toggleBtn = $("toggleBtn");
    const resetBtn  = $("resetBtn");
    const minWheel  = $("minWheel");
    const secWheel  = $("secWheel");
    const minList   = $("minList");
    const secList   = $("secList");
    const pickerArea= $("pickerArea");
    const swEl      = $("stopwatch");

    /* ===== Timer core ===== */
    let state={running:false,durationMs:30000,endAt:0,raf:0,cycles:0,remainingMs:null};
    let lastDurationMs = 30000; // เก็บค่าล่าสุดที่ใช้

    function format(ms){
      ms=Math.max(0,Math.round(ms));
      const totalSec=Math.floor(ms/1000),
            mm=Math.floor(totalSec/60).toString().padStart(2,'0'),
            ss=(totalSec%60).toString().padStart(2,'0');
      return `${mm}:${ss}`;
    }
    function renderRemaining(ms){ timeEl.textContent=format(ms); }

    function toStart(){ toggleBtn.textContent='เริ่ม'; toggleBtn.classList.remove('btn-stop'); toggleBtn.classList.add('btn-start'); }
    function toStop(){  toggleBtn.textContent='พัก'; toggleBtn.classList.remove('btn-start'); toggleBtn.classList.add('btn-stop'); }

    function setControls(){
      if(state.running){
        pickerArea.classList.add('hidden');
        root.classList.add('running');
        toStop();
      }else{
        root.classList.remove('running');
        toStart();
      }
    }

    function scheduleNextCycle(){
      state.cycles++; cyclesEl.textContent=state.cycles;
      const PLUS_ONE_SECOND = 1000;
      state.endAt = performance.now() + state.durationMs + PLUS_ONE_SECOND;
    }

    function tick(){
      if(!state.running) return;
      const now=performance.now(), remaining=state.endAt-now;
      if(remaining<=0){
        scheduleNextCycle();
        renderRemaining(state.durationMs);
      }else{
        renderRemaining(remaining);
      }
      state.raf=requestAnimationFrame(tick);
    }

    /* ===== Wheel Picker (วงล้อแบบไม่วน) ===== */
    const rowH = 44;
    const visibleItems = 5; // จำนวนรายการที่มองเห็น

    // สร้างรายการแบบไม่วน (0-59 เท่านั้น)
    function buildList(list, maxValue) {
      let html = '';
      // เพิ่มรายการว่างด้านบนเพื่อให้แถวที่ 4 เป็นตำแหน่งกลาง
      for (let i = 0; i < 2; i++) {
        html += `<li style="visibility:hidden">-</li>`;
      }
      
      // รายการหลัก 0-59
      for (let i = 0; i <= maxValue; i++) {
        html += `<li data-v="${i}" role="button" tabindex="0" aria-label="${i}">${i}</li>`;
      }
      
      // เพิ่มรายการว่างด้านล่าง
      for (let i = 0; i < 2; i++) {
        html += `<li style="visibility:hidden">-</li>`;
      }
      
      list.innerHTML = html;
    }

    function centerOffset(w){
      return (w.clientHeight - rowH)/2;
    }

    // ฟังก์ชันสำหรับอ่านค่าจากตำแหน่งที่เลือก (แถวที่ 2)
    function getSelectedValueFromWheel(wheel, maxValue) {
      const scrollPos = wheel.scrollTop;
      const itemHeight = rowH;
      
      // คำนวณตำแหน่งที่เลือก (แถวที่ 2) - แก้ไขจากแถวที่ 4 เป็นแถวที่ 2
      const index = Math.round((scrollPos - (2 * itemHeight)) / itemHeight);
      return Math.max(0, Math.min(maxValue, index));
    }

    function updateActive(wheel, maxValue) {
      const selectedValue = getSelectedValueFromWheel(wheel, maxValue);
      const items = wheel.querySelectorAll('li[data-v]');
      
      items.forEach(li => {
        li.classList.remove('active');
        const value = parseInt(li.dataset.v);
        if (value === selectedValue) {
          li.classList.add('active');
        }
      });
    }

    function snapTo(wheel, maxValue) {
      const selectedValue = getSelectedValueFromWheel(wheel, maxValue);
      setWheelValue(wheel, selectedValue, maxValue);
    }

    function setWheelValue(wheel, value, maxValue) {
      value = Math.max(0, Math.min(maxValue, value));
      const itemHeight = rowH;
      const targetScroll = (2 * itemHeight) + (value * itemHeight); // เปลี่ยนจาก 3 เป็น 2
      
      wheel.scrollTo({ top: targetScroll, behavior: 'smooth' });
      updateActive(wheel, maxValue);
      
      if (wheel === minWheel || wheel === secWheel) {
        applyDurationFromWheels();
      }
    }

    function getDurationFromWheels(){
      const m = getSelectedValueFromWheel(minWheel, 59);
      const s = getSelectedValueFromWheel(secWheel, 59);
      return (m * 60 + s) * 1000;
    }

    function applyDurationFromWheels(){
      state.durationMs = getDurationFromWheels();
      lastDurationMs = state.durationMs; // บันทึกค่าล่าสุด
      renderRemaining(state.durationMs);
    }

    function attachKinetic(wheel, maxValue){
      let dragging=false, lastY=0, lastT=0, vel=0, raf=0;
      // ปรับค่าความฝืดและความเร็วต่ำสุดเพื่อให้เลื่อนสะเถียรมากขึ้น
      const friction=0.85, minVel=0.01;
      function now(){ return performance.now(); }
      function stopRAF(){ if(raf){ cancelAnimationFrame(raf); raf=0; } }
      function onStart(y){ 
        dragging=true; 
        vel=0; 
        lastY=y; 
        lastT=now(); 
        stopRAF(); 
      }
      function onMove(y){
        if(!dragging) return;
        const t=now(), dy=y-lastY, dt=Math.max(1, t-lastT);
        wheel.scrollTop = wheel.scrollTop - dy;
        vel = (dy/dt);
        lastY=y; lastT=t;
        updateActive(wheel, maxValue);
      }
      function onEnd(){
        if(!dragging) return;
        dragging=false;
        function step(){
          vel *= friction;
          if(Math.abs(vel) < minVel){
            snapTo(wheel, maxValue);
            return;
          }
          wheel.scrollTop = wheel.scrollTop - vel*16;
          updateActive(wheel, maxValue);
          raf = requestAnimationFrame(step);
        }
        step();
      }
      
      // เพิ่มการตรวจสอบว่าไม่ได้คลิกที่ stopwatch
      wheel.addEventListener('touchstart', e=>{ 
        if(state.running) return;
        // ตรวจสอบว่าไม่ได้คลิกที่ stopwatch
        if (e.target === swEl || e.target.closest('#stopwatch')) return;
        onStart(e.touches[0].clientY); 
      }, {passive:true});
      
      wheel.addEventListener('touchmove',  e=>{ 
        if(state.running) return;
        onMove(e.touches[0].clientY); 
      }, {passive:true});
      
      wheel.addEventListener('touchend',   ()=>{ 
        if(state.running) return;
        onEnd(); 
      }, {passive:true});
      
      wheel.addEventListener('mousedown', e=>{ 
        if(state.running) return;
        // ตรวจสอบว่าไม่ได้คลิกที่ stopwatch
        if (e.target === swEl || e.target.closest('#stopwatch')) return;
        onStart(e.clientY); 
        e.preventDefault(); 
      });
      
      wheel.addEventListener('mousemove', e=>{ 
        if(state.running) return;
        if(dragging) onMove(e.clientY); 
      });
      
      wheel.addEventListener('mouseup',   ()=>{ 
        if(state.running) return;
        onEnd(); 
      });
      
      // ลบเสียงเลื่อนวงล้อออก
      wheel.addEventListener('scroll', ()=>{
        if(!dragging) updateActive(wheel, maxValue);
      }, {passive:true});
    }

    function setupWheel(wheel, listEl, maxValue){
      buildList(listEl, maxValue);
      const off=centerOffset(wheel);
      listEl.style.paddingTop = off + 'px';
      listEl.style.paddingBottom = off + 'px';

      // ตั้งค่าเริ่มต้นที่ตำแหน่งแถวที่ 2 (ค่า 30)
      const itemHeight = rowH;
      wheel.scrollTop = (2 * itemHeight) + (30 * itemHeight); // เปลี่ยนจาก 3 เป็น 2

      let timer=null;
      function onScroll(){
        updateActive(wheel, maxValue);
        clearTimeout(timer);
        timer=setTimeout(()=>snapTo(wheel, maxValue), 120);
      }
      wheel.addEventListener('scroll', onScroll, {passive:true});
      ['touchend','mouseup','mouseleave','blur'].forEach(ev =>
        wheel.addEventListener(ev, ()=>snapTo(wheel, maxValue), {passive:true})
      );

      wheel.addEventListener('click', e=>{
        if(state.running) return;
        const li=e.target.closest('li[data-v]'); if(!li) return;
        setWheelValue(wheel, Number(li.dataset.v), maxValue);
      });

      wheel.tabIndex=0;
      wheel.addEventListener('keydown', e=>{
        if(state.running) return;
        const v=getSelectedValueFromWheel(wheel, maxValue);
        if(e.key==='ArrowUp'){
          e.preventDefault();
          setWheelValue(wheel, Math.max(0, v-1), maxValue);
        }
        if(e.key==='ArrowDown'){
          e.preventDefault();
          setWheelValue(wheel, Math.min(maxValue, v+1), maxValue);
        }
      });

      attachKinetic(wheel, maxValue);
    }

    // สร้างวงล้อแบบไม่วน
    setupWheel(minWheel, minList, 59);
    setupWheel(secWheel, secList, 59);

    // ตั้งค่าเริ่มต้น 00:30
    setWheelValue(minWheel, 0, 59);
    setWheelValue(secWheel, 30, 59);
    state.durationMs = getDurationFromWheels();
    lastDurationMs = state.durationMs; // บันทึกค่าล่าสุด
    renderRemaining(state.durationMs);

    /* ===== Controls (Countdown) ===== */
    async function start(){
      // ล็อกวงล้อให้ตรงแถบเทาก่อนอ่านค่า
      snapTo(minWheel, 59);
      snapTo(secWheel, 59);

      const now = performance.now();
      const resuming = Number.isFinite(state.remainingMs) && state.remainingMs > 0;

      if(resuming){
        state.running = true;
        state.endAt = now + state.remainingMs;
        state.remainingMs = null;
      }else{
        let dur = getDurationFromWheels();

        if(dur <= 0){
          setWheelValue(minWheel, 0, 59);
          setWheelValue(secWheel, 1, 59);
          dur = 1000;
        }

        state.durationMs = dur;
        lastDurationMs = dur; // บันทึกค่าล่าสุด
        state.running = true;

        const PLUS_ONE_SECOND = 1000;
        state.endAt = now + state.durationMs + PLUS_ONE_SECOND;
      }

      if(!sw.hasStarted){ sw.start(); }

      cancelAnimationFrame(state.raf);
      state.raf=requestAnimationFrame(tick);
      setControls();
      document.activeElement?.blur?.();
      renderRemaining(Math.max(0, state.endAt - now));
    }

    function stop(){
      if(state.running){
        state.remainingMs = Math.max(0, state.endAt - performance.now());
      }
      state.running=false;
      cancelAnimationFrame(state.raf);
      setControls();
    }

    function reset(){
      stop();
      state.cycles=0; cyclesEl.textContent='0';
      state.remainingMs = null;
      pickerArea.classList.remove('hidden');
      
      // ใช้ค่าล่าสุดที่บันทึกไว้แทนที่จะรีเซ็ตเป็น 00:30
      state.durationMs = lastDurationMs;
      renderRemaining(state.durationMs);
      
      // คำนวณค่า min และ sec จาก lastDurationMs
      const totalSec = Math.floor(lastDurationMs / 1000);
      const min = Math.floor(totalSec / 60);
      const sec = totalSec % 60;
      
      setWheelValue(minWheel, min, 59);
      setWheelValue(secWheel, sec, 59);
    }

    toggleBtn.addEventListener('click', ()=>{ state.running ? stop() : start(); });
    resetBtn.addEventListener('click', reset);

    /* ===== Popup open / close ===== */
    if (overlay && modal) {
      const closeOverlay = () => { overlay.style.display = 'none'; };
      
      // กดพื้นที่ว่างเพื่อปิด
      overlay.addEventListener('click', (e) => {
        if (e.target === overlay) closeOverlay();
      });
      
      // กดส่วนบนของการ์ด (ยกเว้นส่วนนาฬิกา) เพื่อปิด
      const topbar = document.querySelector('.loop-countdown .topbar');
      if (topbar) {
        topbar.addEventListener('click', closeOverlay);
      }
    }

    /* ===== Stopwatch (ชม:นาที:วินาที) ===== */
    const MAX_SW_MS = 2 * 60 * 60 * 1000;
    let hasHaltedAll = false;

    function haltAll(){
      if(hasHaltedAll) return;
      hasHaltedAll = true;
      state.running=false;
      cancelAnimationFrame(state.raf);
      setControls();
      sw.pause();
    }

    const sw = {
      hasStarted:false,
      running:false,
      startTime:0,
      elapsed:0,
      raf:0
    };

    function pad2(n){ return n.toString().padStart(2,'0'); }
    function formatSW_HMS(ms){
      const t = Math.max(0, Math.floor(ms/1000));
      const hh = Math.floor(t/3600);
      const mm = Math.floor((t%3600)/60);
      const ss = t%60;
      return `${pad2(hh)}:${pad2(mm)}:${pad2(ss)}`;
    }
    function renderSW(){
      const total = sw.elapsed + (sw.running ? (performance.now() - sw.startTime) : 0);
      swEl.textContent = formatSW_HMS(total);
    }
    function stepSW(){
      if(!sw.running) return;
      const total = sw.elapsed + (performance.now() - sw.startTime);
      swEl.textContent = formatSW_HMS(total);
      if(total >= MAX_SW_MS){
        haltAll();
        return;
      }
      sw.raf = requestAnimationFrame(stepSW);
    }
    sw.start = function(){
      if(!this.hasStarted){ this.hasStarted = true; }
      if(this.running) return;
      this.running = true;
      this.startTime = performance.now();
      cancelAnimationFrame(this.raf);
      this.raf = requestAnimationFrame(stepSW);
      swEl.classList.remove('paused');
    };
    sw.pause = function(){
      if(!this.running) return;
      this.elapsed += performance.now() - this.startTime;
      this.running = false;
      cancelAnimationFrame(this.raf);
      renderSW();
      swEl.classList.add('paused');
    };
    sw.toggle = function(){
      if(hasHaltedAll) return;
      this.running ? this.pause() : this.start();
    };
    sw.reset = function(){
      cancelAnimationFrame(this.raf);
      this.running = false;
      this.hasStarted = false;
      this.elapsed = 0;
      this.startTime = 0;
      hasHaltedAll = false;
      renderSW();
      swEl.classList.add('paused');
    };

    let clickTimer=null;
    swEl.addEventListener('click', (e)=>{
      // ป้องกันการเลื่อนวงล้อเวลาเมื่อคลิก stopwatch
      e.stopPropagation();
      if(clickTimer){ clearTimeout(clickTimer); clickTimer=null; }
      clickTimer = setTimeout(()=>{ sw.toggle(); }, 220);
    });
    swEl.addEventListener('dblclick', (e)=>{
      // ป้องกันการเลื่อนวงล้อเวลาเมื่อดับเบิลคลิก stopwatch
      e.stopPropagation();
      if(clickTimer){ clearTimeout(clickTimer); clickTimer=null; }
      sw.reset();
    });

    swEl.classList.add('paused');
    renderSW();
  })();
  </script>
</body>
</html>
