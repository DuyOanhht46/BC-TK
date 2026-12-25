<!doctype html><html lang="vi"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Phân tích tồn kho VTNet</title>
<style>
:root{color-scheme:light;--ink:#142b32;--muted:#4e6570;--line:#dce7e9;--bg:#f2f7f7;--green:#075850;--mint:#e4f2ec;--old:#ae4628}*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 system-ui,Segoe UI,sans-serif}header{background:#ee0033;color:white;padding:16px 22px;display:flex;align-items:center;justify-content:space-between;gap:12px}header b{letter-spacing:.07em}.brand{display:flex;align-items:center;gap:11px}.mark{background:#fff;color:#ee0033;border-radius:8px;padding:4px 8px;font-weight:900}.badge{font-size:13px;color:#c9f5e2;background:#205052;border-radius:50px;padding:5px 12px;white-space:nowrap}header .badge{color:#ee0033;background:#fff;border:1px solid #fff;font-weight:700}.badge.warn{color:#923a22;background:#ffebde}.pager{display:flex;gap:8px}.chartcol{display:flex;flex-direction:column;gap:10px;min-width:0}.chartcol .scroll table th{padding:6px 10px}.chartcol .scroll table td{padding:5px 10px;line-height:1.15}main{padding:28px 22px 42px}h1,h2,p{margin:0}h1{font-size:clamp(30px,4vw,44px);letter-spacing:-.045em;line-height:1.12}h2{font-size:20px;letter-spacing:-.02em}.muted{color:var(--muted)}.hero,.section-head,.table-tools,.foot{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}.hero p{margin-top:7px}.box,.tile,.filters{background:white;border:1px solid var(--line);border-radius:14px}.filters{margin:22px 0 16px;padding:14px;display:grid;grid-template-columns:repeat(6,minmax(125px,1fr));gap:12px}label{display:grid;gap:5px;font-size:14px;font-weight:650}button,input,select{font:inherit}input,select,button{border:1px solid #b7cbcf;border-radius:8px;background:white;color:var(--ink);padding:8px 11px;min-width:0}button{cursor:pointer;font-weight:650;font-size:14px}button:hover{background:var(--mint)}.primary{background:#ee0033;color:white;border-color:#ee0033}.primary:hover{background:#c8002b}button:disabled{opacity:.45;cursor:default}button:focus-visible,input:focus-visible,select:focus-visible{outline:3px solid #25857d;outline-offset:2px}.metrics{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:12px}.tile{padding:14px 16px;text-align:left}.tile p{font-weight:630;color:var(--muted);font-size:14px}.tile strong{display:block;font-variant-numeric:tabular-nums;font-size:clamp(24px,3vw,34px);letter-spacing:-.045em;line-height:1.25;margin:6px 0}.tile small{font-size:13px;color:var(--muted)}.tile.warn{background:#fff3ea;border-color:#f2d7c5}.tile.warn strong{color:#913a20}.charts{display:grid;grid-template-columns:1.15fr 1fr;gap:14px;margin:16px 0}.pagegrid{display:grid;grid-template-columns:minmax(0,33fr) minmax(0,67fr);gap:16px;align-items:start}.pagecol{min-width:0}.mapbox{display:flex;flex-direction:column}.mapgrid{flex:1;min-height:0;display:grid;grid-template-columns:minmax(0,1.8fr) minmax(0,1fr);gap:12px;align-items:start;margin-top:10px}.mapholder{display:flex;align-items:flex-start;min-height:0}.mapholder svg{width:100%;height:auto;display:block}.vmap34 .m34t{font-size:30px;fill:#41596f}.vmap34 .msea{font-size:28px}.vmap34 .misl{font-size:24px}.provlist{display:grid;grid-template-rows:repeat(17,auto);grid-auto-flow:column;grid-auto-columns:1fr;gap:2px 14px;align-content:start;min-width:0;align-self:stretch}.prov-row{display:grid;grid-template-columns:minmax(0,1fr) auto;align-items:center;gap:5px;width:100%;text-align:left;border:0;padding:3px 0;font-size:12.5px}.prov-row span:first-child{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.prov-row .legend-dot{margin-right:6px;width:8px;height:8px;flex:none}.prov-row .pv{color:var(--muted);font-size:11.5px;white-space:nowrap;font-variant-numeric:tabular-nums}.prov-row.sel{background:var(--mint);border-radius:8px;padding-left:8px;padding-right:8px}.lchip{display:inline-flex;align-items:center;gap:6px;font-size:13px;color:var(--muted);white-space:nowrap}.lchip i{width:12px;height:12px;border-radius:3px;display:inline-block;border:1px solid var(--line)}#snapBox{margin:10px 0}#snapBox>b{display:block;font-size:14px;margin-bottom:2px}#snapList .snaprow{display:flex;align-items:center;gap:10px;border:1px solid var(--line);border-radius:10px;padding:7px 12px;margin:6px 0;background:#fbfdfd}#snapList .snaprow span:first-child{flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;font-size:14px}#snapList button{flex:none;font-size:13px;padding:4px 12px}.box{padding:17px}.chart-row,.age-row{display:grid;align-items:center;gap:8px;width:100%;text-align:left;border:0;padding:8px 0;font-size:14px}.age-row{grid-template-columns:136px minmax(40px,1fr) 61px}.chart-row{grid-template-columns:120px minmax(40px,1fr) 63px}.chart-row span:first-child{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.age-row span:first-child{white-space:nowrap}.chart-row span:last-child,.age-row span:last-child{text-align:right}.cfg-sec{border:1px solid var(--line);border-radius:10px;padding:12px 14px;margin:10px 0}.cfg-sec h3{margin:0 0 8px;font-size:15px}.cfg-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.cfg-grid .full{grid-column:1/-1}.cfg-row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}.cfg-status{font-size:13px}.cfg-status.ok2{color:#08705d;font-weight:650}.cfg-status.bad2{color:#923a22}#importDialog{width:min(980px,calc(100% - 30px))}#dhDialog{width:min(980px,calc(100% - 30px))}.tabbar{display:flex;gap:6px;margin:12px 0 8px;border-bottom:1px solid var(--line)}.tabbtn{border:none;background:none;padding:8px 12px;font-weight:650;color:var(--muted);border-bottom:2px solid transparent;cursor:pointer;border-radius:0}.tabbtn:hover{background:none}.tabbtn.on{color:#ee0033;border-bottom-color:#ee0033}#dhDialog textarea{width:100%;min-height:300px;padding:10px 12px;border:1px solid #b7cbcf;border-radius:8px;font:13px/1.55 Consolas,Menlo,monospace;resize:vertical;margin:8px 0}#dhDialog input{width:100%}.dh-sp{flex:1}.track{height:8px;background:#edf3f4;border-radius:8px;overflow:hidden}.track i{display:block;height:100%;border-radius:8px;background:var(--old)}.stack{display:flex;height:16px;border-radius:6px;overflow:hidden;background:#edf3f4;margin:14px 0 6px}.legend-dot{display:inline-block;width:9px;height:9px;border-radius:3px;margin-right:7px}.section-head p{font-size:14px}.ng-head{flex-wrap:nowrap;align-items:flex-start}.ng-head .ng-tt{flex:1;min-width:0}.ng-head .ng-tt h2{font-size:18px;line-height:1.2}.ng-head .ng-age{display:flex;align-items:center;gap:6px;white-space:nowrap;font-size:13px;font-weight:650;margin:0;margin-top:1px}.ng-head .ng-age select{width:132px;padding:5px 8px;font-size:13px}.table-tools{margin:12px 0}.table-tools input{max-width:100%;width:280px}.scroll{overflow:auto}table{border-collapse:collapse;width:100%;white-space:nowrap;font-size:14px}th,td{padding:11px 10px;text-align:left;border-bottom:1px solid #e8eeee}th{background:#eef5f5;color:#354f59;font-size:13px}td.num,th.num{text-align:right;font-variant-numeric:tabular-nums}.pill{background:#e9f3f2;border-radius:20px;padding:3px 9px}.pill.old{background:#ffebde;color:#923a22}.foot{margin-top:12px;font-size:14px}.actions{display:flex;align-items:center;gap:8px;flex-wrap:wrap}.up{color:#9e3f24}.down{color:#08705d}dialog{padding:22px;border:1px solid var(--line);border-radius:14px;width:min(620px,calc(100% - 30px));color:var(--ink)}dialog::backdrop{background:#102c35a0}dialog p,dialog label{margin:10px 0}.message{min-height:1.5em;color:#8f351f;font-size:14px}.message.info{color:var(--muted)}.slot{display:flex;align-items:center;gap:10px;border:1px solid var(--line);border-radius:10px;padding:9px 12px;margin:8px 0;background:#fbfdfd}.slot .no{width:22px;height:22px;border-radius:50%;background:#eef5f5;color:#354f59;font-weight:700;display:grid;place-items:center;font-size:12px;flex:none}.slot .tx{flex:1;min-width:0}.slot .tx small{display:block;color:var(--muted)}.slot .st{flex:none;font-weight:700;color:#923a22}.slot.ok .st{color:#08705d}#impLog{max-height:170px;overflow:auto;background:#f7fafb;border:1px solid var(--line);border-radius:10px;padding:8px 10px;font-size:13px;line-height:1.5}#impLog .bad{color:#923a22}#impLog .ok{color:#08705d}#impDone{display:none;margin-top:10px;padding:12px 14px;background:var(--mint);border:1.5px solid var(--green);border-radius:12px;color:var(--green);align-items:center;gap:12px;flex-wrap:wrap;font-size:14.5px}#impDone.on{display:flex}#impDone b{font-size:15.5px}#impDone button{margin-left:auto}.improw{display:flex;gap:14px;flex-wrap:wrap;align-items:end;margin:8px 0}.kys{width:100%;border-collapse:collapse;font-size:13px;margin:6px 0}.kys th,.kys td{border-bottom:1px solid #e8eeee;padding:6px 8px;text-align:left}.kys th{background:#eef5f5;color:#354f59}.kys .dup{color:#923a22;font-weight:650}.kys .nw{color:#08705d;font-weight:650}dialog.dzon{outline:3px dashed #25857d;outline-offset:-6px}#dz{border:2px dashed #9db8b8;border-radius:12px;padding:14px 16px;text-align:center;cursor:pointer;margin:10px 0 4px;color:var(--muted);background:#fbfefd}#dz b{display:block;color:var(--ink);font-size:15px;margin-bottom:3px}#dz small{font-size:13px;line-height:1.45}#dz:hover{border-color:#5b9a94}#dz.on{border-color:var(--green);background:var(--mint);outline:2px solid var(--green)}#dz:focus-visible{outline:3px solid #25857d;outline-offset:2px}footer{margin-top:16px;font-size:13px}a{color:var(--green)}[hidden]{display:none!important}.ai-btn{background:#fff;color:#ee0033;border-color:#fff;border-radius:50px;padding:5px 13px;font-size:13.5px;font-weight:700}.ai-btn:hover{background:#ffd9e0}#aiDialog{width:min(980px,calc(100% - 30px))}.ai-top{display:flex;gap:12px;align-items:center}.ai-top h2{margin:0 0 4px;flex:none}.ai-search{display:flex;gap:6px;flex:1;min-width:0}.ai-search input{flex:1;min-width:0;padding:7px 11px;border:1px solid var(--line);border-radius:8px;font:inherit;font-size:13.5px;background:#fff;color:#22404a}.ai-search input:focus{outline:2px solid var(--green);outline-offset:-1px}#aiGo{background:#1a73e8;color:#fff;border-color:#1a73e8}#aiGo:hover{background:#1666cc}.ai-grid{display:grid;grid-template-columns:minmax(220px,1fr) minmax(0,2.2fr);gap:14px;align-items:start}.ai-qlist{display:grid;gap:6px;max-height:60vh;overflow:auto}.ai-q{display:flex;gap:8px;align-items:flex-start;text-align:left;border:1px solid var(--line);background:#fbfdfd;border-radius:10px;padding:8px 10px;font-size:13.5px;line-height:1.35;width:100%}.ai-q:hover{background:var(--mint);border-color:#25857d}.ai-q.on{background:var(--mint);border-color:var(--green)}.ai-q .n{flex:none;width:20px;height:20px;border-radius:50%;background:#eef5f5;color:#354f59;font-weight:700;display:grid;place-items:center;font-size:11px}.ai-ans{min-height:240px;max-height:66vh;overflow:auto;font-size:14px}.ai-ans h3{margin:0 0 6px;font-size:15px}.ai-ans .ai-note{font-size:13px;color:var(--muted);margin:6px 0}.ai-ans table{margin:8px 0}.ai-ans .big{font-size:28px;font-weight:800;letter-spacing:-.02em}@media(max-width:850px){.ai-grid{grid-template-columns:1fr}.ai-qlist{max-height:34vh}}@media(max-width:850px){.pagegrid{grid-template-columns:1fr}.filters{grid-template-columns:repeat(3,1fr)}.charts{grid-template-columns:1fr}.mapgrid{grid-template-columns:minmax(0,2fr) minmax(0,1fr)}}@media(max-width:560px){main{padding:18px 12px}.filters,.metrics{grid-template-columns:repeat(2,minmax(0,1fr))}.tile,.box{padding:12px}.table-tools input{width:100%}.chart-row{grid-template-columns:105px minmax(25px,1fr) 61px}}
</style></head><body>
<header><div class="brand"><span class="mark" aria-hidden="true">VT</span><b>VTNET · KHO VẬT TƯ</b></div><div class="actions" style="margin-left:auto"><button class="ai-btn" id="aiBtn" type="button">✨ Trợ lý AI</button><button class="ai-btn" id="dhBtn" type="button">📤 Điều hành đơn vị</button><span class="badge" id="mode">Dữ liệu mô phỏng</span><button class="ai-btn" id="cfgBtn" type="button">⚙ Cài đặt</button></div></header>
<main>
<div class="pagegrid">
<section class="box mapbox"><div class="section-head"><div><h2>Bản đồ giá trị tồn kho Viettel tỉnh/TP</h2><p class="muted" id="mapNote"></p></div></div>
<div class="mapgrid"><div id="mapHolder" class="mapholder"></div><div id="provList" class="provlist" aria-label="Số liệu tồn kho theo từng tỉnh"></div></div>
<div class="actions" id="mapLegend" aria-hidden="true"></div>
</section>
<div class="pagecol">
<div class="hero"><div><h1>Phân tích tồn kho</h1><p class="muted" id="scope">03 tổng kho và 34 kho tỉnh · Đơn vị giá trị tỷ đồng</p></div><div class="actions"><button id="openImport" class="primary">Nhập Excel</button><button id="reset">Đặt lại bộ lọc</button></div></div>
<section class="filters" aria-label="Bộ lọc">
<label>Khu vực<select id="region"><option value="">Tất cả khu vực</option><option>Khu vực 1</option><option>Khu vực 2</option><option>Khu vực 3</option></select></label><label>Tỉnh<select id="prov"></select></label><label>Loại kho<select id="kind"><option value="">Tất cả loại kho</option><option>Tổng kho</option><option>Kho tỉnh</option><option>Kho nhà thầu</option></select></label><label>Mã kho<select id="warehouse"></select></label><label>Ngày chốt<select id="period"></select></label><label>So sánh với<select id="compare"></select></label>
</section>
<section class="metrics" aria-label="Chỉ số tồn kho">
<div class="tile"><p>Tổng giá trị tồn</p><strong id="total"></strong><small id="totalDelta"></small></div>
<button class="tile warn" id="oldToggle" aria-pressed="false"><p>Tồn từ 3 năm trở lên</p><strong id="oldValue"></strong><small id="oldHint"></small></button>
<div class="tile"><p>Mã vật tư</p><strong id="skus"></strong><small>Mã khác nhau trong phạm vi lọc</small></div>
<div class="tile"><p>Kho có tồn</p><strong id="locations"></strong><small id="facilities"></small></div>
<button class="tile" id="ntToggle" aria-pressed="false"><p>Tồn kho nhà thầu</p><strong id="ntValue"></strong><small id="ntHint"></small></button>
</section>
<div class="charts">
<section class="box"><div class="section-head"><h2>Cơ cấu tuổi tồn</h2><p class="muted">% tổng giá trị tồn</p></div><div id="stack" class="stack" aria-hidden="true"></div><div id="ages"></div></section>
<div class="chartcol"><section class="box"><div class="section-head"><h2>Kho có tồn lâu năm cao nhất</h2><p class="muted">Từ 3 năm · Tỷ đồng</p></div><div id="ranking"></div></section><section class="box"><div class="section-head ng-head"><div class="ng-tt"><h2>Tồn kho theo nhóm ngành hàng</h2><p class="muted" id="nganhDetails"></p></div><label class="ng-age">Nhóm tuổi tồn<select id="ageNganh" title="Cơ cấu tuổi tồn"></select></label></div>
<div class="scroll"><table><thead><tr><th>Ngành hàng</th><th class="num">Số lượng</th><th class="num">Giá trị (tỷ đồng)</th></tr></thead><tbody id="nganhRows"></tbody></table></div>
</section></div>
</div>
</div>
</div>
<section class="box" id="detailBox"><div class="section-head"><div><h2>Chi tiết vật tư</h2><p class="muted">Sắp xếp theo giá trị tồn giảm dần</p></div><button id="export">Xuất CSV cho Excel</button></div>
<div class="table-tools"><input id="query" placeholder="Tìm mã hoặc tên vật tư"><label>Nhóm tuổi tồn<select id="age"></select></label></div>
<div class="scroll"><table><thead><tr><th>Mã vật tư</th><th>Tên vật tư</th><th>Ngành hàng</th><th>Kho</th><th>Tuổi tồn</th><th class="num">Số lượng</th><th class="num">Giá trị (tỷ đồng)</th></tr></thead><tbody id="rows"></tbody></table></div>
<div class="foot"><span id="count" aria-live="polite"></span><div class="pager"><button id="prev">Trang trước</button><button id="next" class="primary">Trang sau</button></div></div>
</section>
<footer class="muted">Bấm nhóm tuổi tồn, kho nhà thầu hoặc tên kho trong biểu đồ để lọc nhanh. Tuổi tồn tính theo ngày từ ngày nhập đến ngày chốt, chia 6 nhóm: dưới 90 ngày, 90 ngày–6 tháng, 6 tháng–1 năm, 1–dưới 2 năm, 2–dưới 3 năm, từ 3 năm.</footer>
</main>
<dialog id="importDialog" aria-labelledby="importTitle"><form id="importForm"><h2 id="importTitle">Nhập dữ liệu tồn kho</h2><p class="muted">Nạp tệp theo mẫu 9 cột, hoặc file SAP gốc như tool Tổng hợp tồn kho: ZIM nhiều sheet TC_xxx (+Tổng hợp) hoặc MB52 tiếng Anh, kèm Thông tin phụ trợ (tự map Plant → Tỉnh → Khu vực). Chọn thư mục để tự rà, kéo thả hoặc chọn nhiều tệp — tự nhận loại file, tự suy ngày chốt (tên file/thư mục trước, rồi nội dung file); nhiều file tồn kho cùng kỳ tự gộp, mỗi kỳ nhập xong thành một ngày chốt để so sánh. Không giới hạn dung lượng; dữ liệu chỉ lưu trong phiên làm việc của trang này.</p><div class="actions"><button type="button" id="dirBtn" class="primary">📁 Chọn thư mục để tự rà</button><button type="button" id="pickFiles">Chọn tệp</button><label>Ưu tiên lấy ngày từ<select id="optMode"><option value="name" selected>Tên file/thư mục trước, rồi nội dung</option><option value="auto">Nội dung file trước, rồi tên file</option></select></label></div><div id="snapBox"><b>Dữ liệu đã nhập trong phiên (bấm Xóa để bỏ kỳ)</b><div id="snapList"></div></div><div id="dz" role="button" tabindex="0" aria-label="Kéo thả thư mục hoặc nhiều file vào đây, hoặc bấm để chọn file"><b>Hoặc kéo thả thư mục / nhiều file vào đây (hoặc bấm để chọn file)</b><small>Dữ liệu tồn kho của các tỉnh — nhiều file cùng kỳ gộp · Thông tin phụ trợ · Ngành hàng (.xlsx)</small></div><input id="dirin" type="file" webkitdirectory directory multiple hidden><input id="file" type="file" accept=".xlsx,.xlsm,.csv" multiple hidden><div id="slots"></div><div id="kysBox"></div><div class="improw"><label>Ngày chốt (bỏ trống = tự nhận biết)<input id="importDate" type="date"></label><label>Dòng không có ngày nhập tính vào<select id="noDateOpt"><option value="old" selected>Tồn từ 3 năm trở lên</option><option value="new">Dưới 90 ngày</option></select></label></div><button type="button" id="template">Tải mẫu CSV</button><p class="message" id="error" role="status"></p><div id="impLog" hidden></div><div id="impDone" role="status"><span id="impDoneTxt"></span><button type="button" id="impDoneGo" class="primary">Xem kết quả trên dashboard</button></div><div class="actions"><button class="primary" type="submit" id="importSubmit">Nhập dữ liệu</button><button type="button" id="closeImport">Đóng</button></div></form></dialog>
<dialog id="aiDialog" aria-labelledby="aiTitle"><div class="ai-top"><h2 id="aiTitle">✨ Trợ lý AI</h2><div class="ai-search"><input id="aiQ" type="text" placeholder="Hỏi về tồn kho, 03 tổng kho, 34 kho tỉnh, cảnh báo..." aria-label="Câu hỏi cho trợ lý AI"><button type="button" id="aiGo">Gửi</button><button type="button" id="aiClose">Đóng</button></div></div><p class="muted">Chọn câu hỏi mẫu hoặc gõ câu hỏi tự do — trợ lý tổng hợp số liệu trực tiếp từ kỳ chốt và bộ lọc đang hiển thị trên dashboard.</p><div class="ai-grid"><div class="ai-qlist" id="aiQList" aria-label="Câu hỏi mẫu"></div><div class="ai-ans" id="aiAnswer"></div></div></dialog>
<dialog id="cfgDialog" aria-labelledby="cfgTitle"><h2 id="cfgTitle">⚙ Cài đặt</h2>
<div class="cfg-sec"><h3>Đơn vị soạn thảo &amp; ngưỡng cảnh báo</h3>
<div class="cfg-grid">
<label>Cấp trên<input id="cfgCapTren" type="text"></label>
<label>Đơn vị soạn thảo<input id="cfgDonVi" type="text"></label>
<label>Địa điểm<input id="cfgDiaDiem" type="text"></label>
<label>Chức danh người ký<input id="cfgChucDanh" type="text"></label>
<label>Số hiệu văn bản<input id="cfgSoHieu" type="text"></label>
<label>Thời hạn phản hồi (ngày)<input id="cfgHanTra" type="number" min="1"></label>
</div>
<div class="cfg-grid" style="margin-top:10px">
<label>Ngưỡng &gt;90 ngày — vàng (%)<input id="cfgD90y" type="number" min="0" max="100"></label>
<label>Ngưỡng &gt;90 ngày — đỏ (%)<input id="cfgD90r" type="number" min="0" max="100"></label>
<label>Ngưỡng &gt;365 ngày — vàng (%)<input id="cfgD365y" type="number" min="0" max="100"></label>
<label>Ngưỡng &gt;365 ngày — đỏ (%)<input id="cfgD365r" type="number" min="0" max="100"></label>
</div>
<label class="cfg-row" style="margin-top:10px"><input id="cfgNoTender" type="checkbox" style="width:auto"> Không tính tồn kho đấu thầu (loại dòng có từ «đấu thầu» trong tên vật tư/kho)</label>
<div class="cfg-row"><button type="button" id="cfgSave" class="primary">Lưu cài đặt</button><span id="cfgStatus" class="cfg-status muted"></span></div>
</div>
<div class="cfg-sec"><h3>Dữ liệu</h3>
<div class="cfg-row"><button type="button" id="cfgClearChat">Xóa lịch sử hỏi AI</button><button type="button" id="cfgWipe">Xóa toàn bộ dữ liệu đã lưu trên máy</button></div>
<p class="cfg-status muted" id="cfgDataStatus">Lịch sử hỏi AI và các kỳ đã nhập lưu trên máy này — xóa không ảnh hưởng file Excel gốc.</p>
</div>
<div class="actions"><button type="button" id="cfgClose">Đóng</button></div></dialog>
<dialog id="dhDialog" aria-labelledby="dhTitle"><div class="ai-top"><h2 id="dhTitle">📤 Điều hành đơn vị</h2><span class="dh-sp"></span><button type="button" id="dhClose">Đóng</button></div>
<p class="muted" style="font-size:13px">Soạn công văn cảnh báo và email điều hành từ số liệu kỳ chốt đang lọc. Đơn vị, số hiệu, chức danh, ngưỡng cảnh báo lấy theo ⚙ Cài đặt; các trường thể thức còn trống anh tự điền trước khi trình ký.</p>
<div class="tabbar"><button type="button" class="tabbtn on" id="tabCv">Công văn cảnh báo</button><button type="button" class="tabbtn" id="tabMail">Gửi mail đối tượng Viettel tỉnh</button></div>
<div id="paneCv">
<div class="cfg-row"><button type="button" id="cvGen" class="primary">Tạo từ số liệu kỳ chốt</button><button type="button" id="cvCopy">Sao chép</button><button type="button" id="cvWord">Tải Word (.doc)</button></div>
<textarea id="cvText" spellcheck="false" placeholder="Bấm «Tạo từ số liệu kỳ chốt» để soạn công văn cảnh báo tự động, rồi chỉnh trực tiếp tại đây…"></textarea>
</div>
<div id="paneMail" hidden>
<div class="cfg-grid">
<label class="full">Mail người nhận — các đối tượng Viettel tỉnh (cách nhau bằng dấu phẩy)<input id="mTo" type="text" placeholder="VD: kdv_v410@viettel.com.vn, kdv_v830@viettel.com.vn"></label>
<label class="full">Chủ đề<input id="mSub" type="text"></label>
</div>
<label style="display:block">Nội dung<textarea id="mBody" spellcheck="false" style="min-height:240px"></textarea></label>
<div class="cfg-row"><button type="button" id="mOutlook" class="primary">Mở Outlook để gửi</button><button type="button" id="mGen">Tạo nội dung từ số liệu</button><button type="button" id="mCopy">Sao chép nội dung</button></div>
<p class="cfg-status muted" id="mStatus">Nút «Mở Outlook để gửi» mở cửa sổ soạn thư Outlook với người nhận, chủ đề và nội dung đã điền — anh kiểm tra rồi bấm Gửi trong Outlook.</p>
</div>
</dialog>
<script>
"use strict";
const $ = (id) => document.getElementById(id);
const amount = new Intl.NumberFormat("vi-VN", {maximumFractionDigits: 1});
const exact = new Intl.NumberFormat("vi-VN", {maximumFractionDigits: 4});
const count = new Intl.NumberFormat("vi-VN", {maximumFractionDigits: 0});
const ages = ["Dưới 90 ngày", "90 ngày–6 tháng", "6 tháng–1 năm", "1–dưới 2 năm", "2–dưới 3 năm", "Từ 3 năm"];
const colors = ["#168477","#509ca0","#7fae8f","#d99b47","#c2724a","#ad4c30"];
const provinces = [
  ["Hà Nội","Bắc Ninh","Thái Nguyên","Cao Bằng","Điện Biên","Phú Thọ","Hải Phòng","Hưng Yên","Tuyên Quang","Lào Cai","Lai Châu","Sơn La","Lạng Sơn","Quảng Ninh","Ninh Bình","Thanh Hóa","Nghệ An","Hà Tĩnh"],
  ["Quảng Trị","Huế","Đà Nẵng","Quảng Ngãi","Gia Lai","Đắk Lắk","Khánh Hòa","Lâm Đồng"],
  ["TP. Hồ Chí Minh","Đồng Nai","Tây Ninh","Đồng Tháp","Vĩnh Long","Cần Thơ","An Giang","Cà Mau"]
];
/* Bản đồ 34 tỉnh + biển đảo (port từ tool VTNet Quản lý tồn kho tỉnh — vị trí đảo chuẩn đã duyệt) */
const VNHS = {"HS": "M1392.3,917.3L1391.5,918.8L1388.0,919.2L1387.6,916.7L1388.7,915.5L1391.1,914.9ZM1395.0,920.3L1394.0,922.5L1391.9,922.6L1390.9,920.4L1391.9,918.7L1393.8,919.2ZM1390.5,936.7L1389.8,937.3L1387.4,937.6L1386.6,936.1L1387.6,934.7L1389.6,934.9ZM1396.0,951.0L1393.9,952.9L1391.5,952.2L1390.2,950.9L1391.1,949.0L1393.8,948.6ZM1400.8,968.6L1398.8,971.0L1394.5,972.3L1391.9,968.1L1393.5,965.3L1398.1,965.2ZM1341.8,996.6L1340.0,998.6L1335.7,998.3L1335.4,996.2L1336.4,993.9L1339.7,992.8ZM1304.0,1046.4L1302.8,1047.8L1300.1,1047.5L1299.5,1046.3L1300.7,1044.5L1303.3,1044.1ZM1299.3,1050.3L1298.1,1051.9L1297.1,1051.5L1295.5,1050.7L1296.9,1048.9L1298.2,1048.9ZM1300.9,1077.8L1299.6,1079.2L1298.4,1079.1L1296.9,1077.3L1297.7,1076.0L1299.6,1075.9ZM1304.1,1081.6L1302.3,1083.0L1300.9,1082.9L1299.5,1081.3L1300.5,1080.3L1302.7,1080.5ZM1312.5,1089.1L1311.0,1090.7L1309.4,1090.6L1307.1,1089.4L1309.1,1086.6L1310.9,1087.3ZM1451.9,978.0L1450.8,978.9L1448.8,979.4L1447.8,977.5L1448.5,976.3L1450.4,976.0Z", "TS": "M1311.7,1855.5L1310.6,1857.9L1308.0,1857.6L1305.9,1855.0L1307.5,1853.5L1309.9,1853.6ZM1321.2,1852.7L1319.9,1854.3L1317.8,1854.9L1315.7,1853.2L1317.9,1851.3L1319.6,1850.9ZM1346.9,2080.9L1345.6,2083.1L1343.4,2083.1L1342.7,2080.8L1343.2,2079.6L1346.0,2079.4ZM1343.4,2102.3L1339.7,2104.7L1336.7,2104.9L1334.7,2101.3L1335.9,2099.2L1340.5,2099.0ZM1302.3,2114.4L1300.9,2116.7L1298.3,2116.1L1296.6,2114.2L1298.5,2112.5L1300.7,2113.4ZM1479.5,2209.3L1478.1,2211.0L1475.2,2211.9L1473.5,2209.6L1475.3,2207.3L1479.3,2207.2Z", "PQ": "M238.4,1836.1L250.8,1845.3L253.6,1866.7L245.3,1885.2L235.6,1897.3L225.9,1883.8L223.2,1862.4L230.1,1846.7Z"};
const VN34={"W":1000,"H":2260,"d":{"AGG":"M319.09,1855.12L313.08,1848.42L321.15,1851.09L333.82,1833.24L371.88,1834.39L403.4,1805.88L393.83,1781.56L405.41,1771.65L428.08,1805.66L438.21,1807.06L440.87,1827.18L464.86,1833.8L468.55,1847.64L457.96,1862.41L420.86,1880.09L463.83,1921.13L434.87,1951.38L445.64,1958.36L440.78,1967.38L429.19,1962.04L433.66,1996.64L390.35,1971.66L367.58,1975.6L375.56,1930.47L404.48,1915.87L357.45,1877.08L335.24,1888.3L319.09,1855.12Z","BNH":"M532.47,340.69L515.37,324.01L510.65,292.87L521.62,278.79L530.95,284.79L538.02,252.63L549.45,251.97L549.93,267.78L566.27,271.04L573.64,284.4L611.2,254.31L642.45,261.08L651.47,279.33L664.46,280.89L668.5,296.07L655.12,316.92L585.35,307.93L569.61,313.65L564.36,342.18L532.47,340.69Z","CMU":"M374.06,2111.83L350.52,2103.58L376.2,2080L359.89,2077.5L367.58,1975.6L390.35,1971.66L433.66,1996.64L430.33,1960.4L463.27,1966.14L469.46,1992.62L505.42,1993.64L503.27,2016.31L456.15,2038.95L404.25,2102.8L374.06,2111.83Z","CTO":"M455.16,1967.97L441.71,1967.67L445.64,1958.36L434.85,1951.47L463.83,1921.13L420.86,1880.09L457.96,1862.41L567.79,1967.38L547.97,2001.69L503.28,2016.31L505.42,1993.64L469.46,1992.62L464.97,1968.01L455.16,1967.97Z","CBG":"M516.57,124.07L495.66,120.07L491.37,92.79L461.12,107.97L454.38,90.81L426.58,72.83L467.07,38.83L510.2,67.79L546.88,56.46L565.1,74.49L598.91,63.23L641.65,84.01L626.74,113.81L610.67,112.21L604.73,137.12L590.89,147.31L559.76,132.64L552.19,143.27L541.23,141.16L537.96,116.63L516.57,124.07Z","DNG":"M821.54,1195.8L815.5,1203.05L797.12,1194.39L800.85,1173.78L764.64,1163.25L751.37,1136.88L716.26,1125.77L693.2,1090.83L692.81,1078.28L718.59,1068.7L728.79,1048.88L748.84,1044.45L760.84,1054.26L788.63,1022.87L827.65,1023.69L817.76,1033.65L826.43,1043.01L832.52,1032.24L845.34,1033.52L835.03,1041.37L840.09,1057.4L902.23,1139.29L844.01,1153.58L833.91,1191.38L823.18,1187.39L821.54,1195.8Z","DLK":"M808.47,1586.18L789,1566.87L801.18,1555.77L785.62,1546.76L792.03,1538.57L781.17,1508.66L740.71,1510.32L732.25,1498.6L731.02,1476.42L747.06,1437.76L760.21,1427.74L820.35,1422.91L848.53,1432.86L871.38,1476.43L893.47,1481.72L920.19,1446.01L909.85,1413.84L897.24,1411.86L902.21,1401.81L938.92,1406.64L969.14,1384.61L983.23,1415.02L974.69,1422.39L970.75,1411.06L967.53,1424.98L978.27,1429.29L978.42,1461.23L1000,1501.11L960.74,1505.86L931.85,1525.74L920.2,1559.03L896.84,1556.34L892.21,1581.06L867.16,1579.57L833.93,1600.8L817.32,1598.68L808.47,1586.18Z","DBN":"M110.64,324.83L103.86,308.25L89.59,303.38L101.88,297.48L108.06,275.94L98.03,279.82L114.81,257.48L114.33,238.29L99.15,240.87L93.28,220.33L92.21,236.12L71.27,247.56L62.89,209.85L3.27,155.03L0,137.9L14.94,139.42L22.56,120.47L49.33,161.32L71.45,174.64L69.5,162.34L78.89,164.52L91.15,189.05L105.56,183.01L113.82,194.73L129.97,183.93L154.86,192.91L168.35,176.1L185.7,204.66L197.91,243.71L177.18,278.9L161.17,281.88L176.41,300.53L174.03,331.32L155.53,326.43L155.28,354.42L131.99,355.81L110.64,324.83Z","DNI":"M640.38,1800.42L647.73,1792.93L631.34,1771.44L636.76,1757.76L656.76,1757.77L650.41,1736.42L657.23,1718.05L644.37,1721.39L632.35,1708.6L636.07,1696.18L618.89,1715.79L600.79,1710.93L603.16,1697.1L584.91,1695.56L594.13,1683.58L583.33,1627.28L625.71,1628.17L635.63,1611.87L663.95,1610.21L691.75,1581.15L695.6,1619.68L708.34,1622.97L722.47,1645.39L700.75,1674.8L738.52,1713.96L718.01,1759.13L738.26,1769.31L742.56,1792.71L724.83,1794.07L707.51,1813.42L705.11,1801.13L689.89,1798.7L661.71,1826.19L630.77,1809.98L640.38,1800.42Z","DTP":"M472.07,1874.61L456.87,1861.17L468.55,1847.64L466.04,1835.59L440.68,1826.97L438.21,1807.06L428.08,1805.66L415.58,1778.81L436.28,1786.2L454.82,1771.24L514.58,1831.97L566.14,1825.07L589.36,1852.5L628.74,1837.46L637.61,1852.31L629.93,1881.41L577.99,1860.25L539.03,1869.34L524.62,1861.56L506.22,1887.36L489.65,1879.5L483.32,1889.51L472.07,1874.61Z","GLI":"M829.49,1427.6L778.87,1424.07L747.06,1437.76L748.56,1405.81L725.78,1367.8L728.19,1345.34L753,1329.14L758.18,1307.12L775.92,1308.19L784.04,1298.3L803.02,1304.33L816.69,1286.85L841.57,1282.78L852.38,1253.04L884.94,1262.76L904.66,1254.09L906.28,1242.01L940.29,1243.65L963.43,1298.47L977.58,1373.6L968.84,1372.4L969.97,1385.54L959.34,1384.47L940.34,1406.23L902.21,1401.81L897.24,1411.86L909.85,1413.84L920.19,1446.01L894.05,1481.56L871.38,1476.44L848.53,1432.86L829.49,1427.6Z","HNI":"M481.32,378.72L477.16,363.85L465.41,368.15L469.39,351.11L431.72,337.73L429.03,316.46L443.63,297.39L456.6,317.74L475.78,316.64L507.27,287.37L517.57,299.09L515.37,324.01L529.68,334.17L512.35,355.6L526.59,386.8L502.69,388.78L495.24,402.92L481.25,395.58L481.32,378.72Z","HTH":"M489.91,763.83L471.55,768.07L457.29,739.64L440.27,745.6L434.95,730.83L415.2,722.2L404.17,704.78L409.06,683.33L481.43,686.51L495.54,659.37L516.71,705L576.38,753.53L586.55,751.11L596.91,774.24L573.61,769.71L550.49,780.74L533.19,776.21L533.67,764.84L517.66,755.82L489.91,763.83Z","HPG":"M587.09,389.23L582.25,379.6L561.03,385.67L547.23,371.55L544.39,343.29L564.36,342.18L569.67,313.57L593.92,307.13L588.23,330.99L629.88,341.83L631.9,362.56L651.59,369.91L633.3,370.45L637.95,387.53L622.97,385.62L619.61,395.93L591.65,398.26L587.09,389.23Z","TTH":"M725.13,1040.74L709.74,1045.76L690.57,1033.02L668.66,1002.48L684.9,998.07L672.33,975.8L708.18,970.38L717.21,947.82L827.65,1023.69L788.04,1023.02L760.55,1054.34L748.84,1044.45L727.8,1049.91L725.13,1040.74Z","HYN":"M538.45,397.05L514.82,366.92L514.13,346.94L523.85,341.02L548.71,347.89L544.92,368.51L561.03,385.67L582.76,379.68L591.57,398.23L617.19,396.55L606.48,404.05L608.6,447.82L573.62,429.74L562.56,436.61L565.64,426.44L538.45,397.05Z","KHA":"M932.31,1721.25L876.51,1680.54L897,1666.56L885.8,1651.54L900.8,1600.7L892.64,1563.46L907.6,1551.62L920.2,1559.03L931.85,1525.74L988.04,1499.82L998.28,1542.68L992.08,1526.01L983,1529.19L989.97,1522.15L983.97,1510.08L964.02,1533.97L984.5,1567.75L978.06,1574.43L958.68,1562.56L971.25,1580.15L964.66,1610.51L976.4,1641.17L965.69,1640.65L960.28,1606.73L966.43,1626.38L953.27,1644.2L964.11,1641.45L969.94,1662.5L955.55,1685.98L942.07,1683.24L940.79,1714.44L932.31,1721.25Z","LCU":"M161.46,176.59L154.86,192.91L129.97,183.93L113.82,194.73L105.56,183.01L85.51,186.08L78.89,164.52L69.5,162.34L67.3,173.68L32.12,140.36L22.86,119.37L36.3,107.7L31.55,100.85L48.57,87.46L97.12,111.74L120.15,135.39L154.75,100.88L159.71,83.31L172.04,87.5L194.4,116.03L192.1,132.41L218.51,140.4L244.43,178.5L250.89,203.15L237.28,211.82L248.4,231.17L242.28,241.19L211.38,223.44L205.26,199.38L181.1,201.06L161.46,176.59Z","LDG":"M761.2,1818.6L742.07,1827.76L732.69,1800.24L742.56,1792.71L740.7,1775.18L718.01,1759.13L738.52,1713.96L700.75,1674.8L722.47,1645.39L708.34,1622.97L695.6,1619.68L692.19,1581.51L711.34,1576.02L723.51,1588.84L739.89,1569.69L740.71,1510.32L780.09,1507.88L792.03,1538.57L785.62,1546.76L801.18,1555.77L789.51,1564.15L791.87,1574.71L817.32,1598.68L833.98,1600.79L867.16,1579.57L897.12,1579.97L898.51,1615.48L885.8,1651.54L897,1666.56L876.51,1680.52L920.99,1717.58L897.98,1742.58L872.22,1744.71L841.43,1778.36L812.07,1778.98L800.11,1808.95L783.64,1806.42L761.2,1818.6Z","LSN":"M584.15,278.65L573.64,284.4L566.27,271.04L550.09,268L559.58,238.64L539.99,224.09L540.63,188.27L558.96,173.09L552.19,143.27L559.75,132.64L576.68,147.61L603.94,138.3L603.41,148.75L621.6,158.85L621.61,203.55L631.74,196.55L667.24,206.28L665.11,222.99L694.26,240.05L705.23,235.15L713.37,246.47L713.17,256.1L691.96,263.69L698.52,288.74L668.07,294.5L642.45,261.08L618.77,254.16L603.29,256.16L584.15,278.65Z","LCI":"M272.77,247.62L244.16,245.45L248.4,231.14L237.28,211.82L250.88,203.19L244.43,178.5L218.51,140.4L192.1,132.41L197.51,123.38L188.65,113.64L203.55,84.74L248,126.36L267.05,84.42L289.55,78.7L289.86,92.72L316.47,113.18L309.76,122.8L332.37,148.59L328.49,163.96L336.39,156.72L357.5,174.54L369.23,172.07L403.69,225.31L403.38,244.03L374.5,253.73L375.94,292.03L359.51,294.48L353.43,283.03L333.83,280.67L311.8,290.42L291.57,273.65L299.36,247.84L272.77,247.62Z","NAN":"M378.01,655.82L354.18,654.43L277.81,597.77L235.78,581.62L269.84,554.42L262.66,528.78L309.92,525.34L325.11,538.65L340.91,537.41L343.79,525.87L367.52,512.57L379.14,483.8L412.68,495.05L408.17,520.01L425.77,534.9L430.15,558.26L438.35,549.28L443.35,561.03L461.8,559.9L480.97,581.23L500.36,586.9L475.02,623.4L494.08,659.02L482.99,686.04L421.13,684.76L408.24,666.66L378.01,655.82Z","NBH":"M516.59,469.03L464.29,431.96L483.95,439.99L483.89,424.92L493.66,431.15L493.34,420.62L507.49,422.74L495.24,402.92L502.69,388.78L529.86,383.98L565.64,426.44L562.42,436.5L573.62,429.74L606.81,447.33L576.58,457.84L539.36,500.03L541.96,492.59L530.41,489.23L537.34,474.53L516.59,469.03Z","PTO":"M399.21,401.67L367.57,389.48L367.6,375.89L391.81,380.48L394.39,370.03L371.64,336.39L377.85,324.07L364.43,293.43L376.36,290.86L374.5,253.73L402.6,238.41L422.18,247.07L431.24,268.47L465.64,259.18L494.47,283.76L490.97,307.34L478.67,307.24L475.78,316.64L457.21,318.04L449.56,300.12L438.85,299.67L430.13,333.6L469.39,351.11L465.52,368.38L477.16,363.85L481.25,395.58L507.49,422.74L493.34,420.62L493.66,431.15L483.89,424.92L489.93,435.35L482.52,439.93L437.24,427.8L399.21,401.67Z","QNI":"M791.55,1304.09L784.04,1298.3L775.92,1308.19L758.16,1307.13L753,1329.14L726.66,1349.51L712.84,1336.1L717.23,1292.13L730.89,1280.68L738.61,1251.56L733.2,1226.46L744.81,1215.31L727.89,1198.25L749.07,1188.84L745.66,1141.48L753.7,1139.53L764.64,1163.25L800.85,1173.78L795.02,1190.82L815.5,1203.05L822.8,1187.59L833.91,1191.38L844.01,1153.58L914.15,1136.45L930.27,1162.57L924.79,1185.09L949.18,1256.18L928.15,1238.42L906.27,1242.02L904.66,1254.09L884.94,1262.76L852.39,1253.03L841.57,1282.78L791.55,1304.09Z","QNH":"M643.77,360.05L641.46,367.41L631.9,362.56L629.37,341.56L588.23,330.99L595.69,309.03L655.12,316.92L677.68,287.36L698.78,288.46L692.36,263.28L727.08,246.42L738.3,256.97L781.38,247.58L813.13,271.84L796.7,279.19L787.08,265.51L767.41,268.12L767.24,286.53L756.02,281.63L746.74,299.51L737.49,292.69L738.91,299.55L721.71,299.69L714.2,329.93L728.96,314.85L726.39,301.7L747.34,310.12L717.82,335.34L714.18,329.95L710.55,342.49L685.6,351.26L662.53,346.7L643.77,360.05Z","QTI":"M672.32,975.81L684.9,998.05L672.35,994.91L673.76,1010.29L659.36,1010.11L645.17,976.43L628.31,995.04L621.11,990.97L618.36,970.32L604.24,961.86L602.32,909.96L587.04,911.69L568.59,868.99L553.98,871.95L492.81,815.79L473.35,784.15L478.1,769.61L517.5,755.79L544.9,779.88L565.33,780.54L573.65,769.7L596.91,774.25L588.54,796.47L613.04,841.88L680.06,898.87L683.9,916.78L717.3,947.7L708.18,970.38L672.32,975.81Z","SLA":"M225.68,362.97L209.67,389.29L179.57,365.56L168.28,371.51L144.98,356.6L155.49,353.95L155.53,326.43L174.03,331.32L176.41,300.53L161.17,281.88L177.18,278.9L197.91,243.71L181.72,211.55L190.49,194.09L205.26,199.38L211.36,223.41L232.87,242.43L299.36,247.84L291.57,273.65L311.59,290.32L353.61,283.17L368.43,296.7L377.85,324.07L370.61,333.51L394.44,373.22L391.81,380.48L367.6,375.89L368.87,390.72L354.35,401.73L278.75,347.1L225.68,362.97Z","TNH":"M522.56,1832.53L458.45,1772.96L496.73,1761.62L506.36,1785.77L518.1,1789.22L519.35,1777.93L552.98,1796.13L545.76,1778.19L552.68,1759.04L508.34,1725.73L513.69,1702.53L500.69,1680.65L510.96,1669.7L520.51,1675.12L535.99,1654.68L588.75,1670.59L594.11,1684.93L571.66,1717.2L588.37,1747.56L575.8,1767.41L599.8,1780.11L590.46,1800.9L603.37,1816.3L625.93,1816.71L629.44,1834.49L620.42,1846.05L615.44,1839.81L589.36,1852.5L566.14,1825.07L522.56,1832.53Z","TNN":"M474.59,269.75L455.6,244.85L466.06,204.5L448.96,167.9L471.9,128.73L462.71,108.18L491.35,92.79L500.13,123.84L514.76,127.71L537.96,116.63L541.22,141.15L556.83,147.7L558.96,173.09L540.63,188.27L539.99,224.09L559.58,238.64L552.32,254.88L534.72,254.98L530.95,284.79L521.62,278.79L512.19,294.49L474.59,269.75Z","THA":"M459.85,560.05L445.03,561.9L438.07,549.21L427.88,555.82L425.77,534.9L408.17,520.01L412.97,495.5L378.26,483.95L388.92,470.01L380.01,460.91L336.93,448.72L337.42,432.13L351.47,425.46L344.48,416.54L317.14,430.96L305.99,413.93L340.2,390.51L359.42,401.57L376.24,388.14L437.24,427.8L463.91,431.01L521.42,474.16L536.8,474L504.24,532.6L503.25,582.86L484.16,583.13L459.85,560.05Z","HCM":"M609.78,1814.95L590.46,1800.9L599.8,1780.12L575.8,1767.41L588.37,1747.56L571.66,1717.2L586.47,1694.79L603.16,1697.1L603.32,1713.35L619.25,1715.7L635.29,1696.1L632.35,1708.6L644.37,1721.39L656.4,1715.72L656.83,1757.63L636.76,1757.76L631.34,1771.44L647.73,1792.93L629.93,1806.59L639.65,1818.94L661.71,1826.19L692.06,1798.3L711.09,1812.47L724.98,1794.01L742.07,1827.76L675.4,1863.08L679.52,1846.56L660.47,1837.71L659.97,1850.7L637.61,1852.31L627.05,1818.17L609.78,1814.95Z","TQG":"M368.95,172.06L357.5,174.54L336.39,156.72L328.49,163.96L332.37,148.59L309.76,122.8L316.47,113.18L298.87,99.13L332.04,76.78L353.26,81.12L371.35,63.69L362.76,39.32L400.93,17.93L421.97,18.66L434.44,0L468.59,33.05L456.74,54.63L441.25,57.3L426.34,75.07L454.38,90.81L472.02,123.99L448.96,167.9L466.06,204.5L455.31,241.51L461.44,264.68L431.24,268.47L422.18,247.07L400.45,238.01L389.66,192.36L372.66,187.1L368.95,172.06Z","VLG":"M533.36,1936.25L483.32,1889.51L489.65,1879.5L506.22,1887.36L524.62,1861.56L539.03,1869.34L579.36,1860.32L634.97,1887.18L612.81,1912.39L620.76,1925.54L615.31,1934.86L595.31,1933.74L606.55,1955.64L592.2,1973.55L577.29,1975.94L533.36,1936.25Z"},"c":{"AGG":[403.0,1883.3],"BNH":[583.4,295.3],"CMU":[416.0,2029.8],"CTO":[494.2,1944.7],"CBG":[539.6,92.4],"DNG":[795.8,1105.3],"DLK":[861.8,1492.7],"DBN":[119.8,239.6],"DNI":[668.3,1703.8],"DTP":[514.3,1838.7],"GLI":[860.4,1355.0],"HNI":[485.7,341.3],"HTH":[491.8,726.3],"HPG":[591.6,359.0],"TTH":[735.5,1006.0],"HYN":[563.5,395.1],"KHA":[933.8,1614.2],"LCU":[143.2,153.0],"LDG":[797.1,1671.0],"LSN":[611.8,220.7],"LCI":[302.3,190.2],"NAN":[383.1,592.3],"NBH":[534.4,437.6],"PTO":[429.2,338.5],"QNI":[821.4,1229.0],"QNH":[696.0,304.0],"QTI":[599.5,875.7],"SLA":[264.2,313.7],"TNH":[550.6,1757.6],"TNN":[503.2,195.5],"THA":[435.1,477.6],"HCM":[641.3,1781.1],"TQG":[403.6,128.2],"VLG":[565.0,1909.4]},"n":{"AGG":"An Giang","BNH":"Bắc Ninh","CMU":"Cà Mau","CTO":"Cần Thơ","CBG":"Cao Bằng","DNG":"Đà Nẵng","DLK":"Đắk Lắk","DBN":"Điện Biên","DNI":"Đồng Nai","DTP":"Đồng Tháp","GLI":"Gia Lai","HNI":"Hà Nội","HTH":"Hà Tĩnh","HPG":"Hải Phòng","TTH":"Huế","HYN":"Hưng Yên","KHA":"Khánh Hòa","LCU":"Lai Châu","LDG":"Lâm Đồng","LSN":"Lạng Sơn","LCI":"Lào Cai","NAN":"Nghệ An","NBH":"Ninh Bình","PTO":"Phú Thọ","QNI":"Quảng Ngãi","QNH":"Quảng Ninh","QTI":"Quảng Trị","SLA":"Sơn La","TNH":"Tây Ninh","TNN":"Thái Nguyên","THA":"Thanh Hóa","HCM":"TP. Hồ Chí Minh","TQG":"Tuyên Quang","VLG":"Vĩnh Long"}}
  
  ;
const MCOL={red:"#E03131",amber:"#F76707",ok:"#2F9E44",none:"#E9EDF2"};
const VN_ALIAS={"hoa lac":"Hà Nội","tp hcm":"TP. Hồ Chí Minh","hcm":"TP. Hồ Chí Minh","thua thien hue":"Huế","thua thien - hue":"Huế"};
function mfold(v){return String(v??"").normalize("NFD").replace(/\p{Diacritic}/gu,"").toLowerCase().replaceAll("đ","d").replace(/\./g," ").replace(/\s+/g," ").trim();}
const VN_FOLD={};for(const c in VN34.n)VN_FOLD[mfold(VN34.n[c])]=c;
function vnCodeOf(name){if(!name)return"";const up=String(name).trim().toUpperCase();if(up.length<=4&&VN34.d[up])return up;const f=mfold(name);let c=VN_FOLD[f]||(VN_ALIAS[f]?VN_FOLD[mfold(VN_ALIAS[f])]:"");if(c)return c;const t="tp "+f;if(VN_FOLD[t])return VN_FOLD[t];const t2=f.replace(/^tp /,"");return VN_FOLD[t2]||"";}
function mapSvg(items,selCode,mapTotal){
  const maxV=items.reduce((m,x)=>Math.max(m,x.v),0)||1;
  const has={};for(const x of items)has[x.code]=x;
  const esc=s=>String(s).replace(/[&<>"]/g,ch=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[ch]));
  let s='<svg viewBox="0 0 1520 '+VN34.H+'" class="vmap34" role="img" aria-label="Bản đồ giá trị tồn kho Viettel tỉnh/TP và biển đảo">';
  for(const code in VN34.d){
    const it=has[code],nm=VN34.n[code]||code;
    if(!it){s+='<path data-p="'+code+'" d="'+VN34.d[code]+'" fill="'+MCOL.none+'" stroke="var(--card)" stroke-width="0.6"><title>'+esc(nm+': không có dữ liệu')+'</title></path>';continue;}
    const pct=it.v/maxV,lv=pct>=0.6?"red":pct>=0.3?"amber":"ok";
    const tt=esc(nm+' — tồn '+money(it.v)+' tỷ ('+(mapTotal?amount.format(it.v/mapTotal*100):"0")+'% · '+it.ids.size+' kho'+(it.old?' · tồn lâu '+money(it.old)+' tỷ':'')+')');
    s+='<path data-p="'+code+'" tabindex="0" d="'+VN34.d[code]+'" fill="'+MCOL[lv]+'"'+(selCode===code?' stroke="#14213D" stroke-width="2.4"':' stroke="var(--card)" stroke-width="0.6"')+'><title>'+tt+'</title></path>';
  }
  s+='<path d="'+VNHS.HS+'" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/>'
    +'<path d="'+VNHS.TS+'" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/>'
    +'<path d="'+VNHS.PQ+'" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/>'
    +'<text x="1376" y="1122" class="msea" text-anchor="middle" font-style="italic" style="font-weight:700;fill:#41597A">Q.đảo Hoàng Sa</text>'
    +'<text x="1360" y="2248" class="msea" text-anchor="middle" font-style="italic" style="font-weight:700;fill:#41597A">Q.đảo Trường Sa</text>'
    +'<text x="252" y="1914" class="misl" text-anchor="middle" font-style="italic" fill="#5A6E8C">Phú Quốc</text>'
    +'<g class="vnisles">'
    +'<ellipse cx="759.0" cy="464.8" rx="2.5" ry="1.8" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/><ellipse cx="781.1" cy="365.1" rx="2.5" ry="1.8" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/><ellipse cx="689.9" cy="892.2" rx="2.0" ry="1.4" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/><ellipse cx="952.3" cy="1141.5" rx="2.0" ry="1.4" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/><ellipse cx="926.1" cy="1832.5" rx="2.5" ry="1.8" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/><ellipse cx="308.8" cy="2010.6" rx="3.0" ry="2.1" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/><ellipse cx="339.2" cy="2054.7" rx="2.5" ry="1.8" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/><ellipse cx="348.8" cy="1922.2" rx="2.0" ry="1.4" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/><ellipse cx="366.8" cy="2113.2" rx="2.0" ry="1.4" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/><ellipse cx="605.7" cy="2096.1" rx="3.5" ry="2.4" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/><ellipse cx="615.4" cy="2103.2" rx="2.0" ry="1.4" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/><ellipse cx="597.4" cy="2088.9" rx="2.0" ry="1.4" fill="#C8D6E5" stroke="var(--mut)" stroke-width="0.8" pointer-events="none"/>'
    +'<text x="730" y="440" class="msea" text-anchor="middle" font-style="italic" fill="#5A6E8C">Vịnh Bắc Bộ</text>'
    +'<text x="1085" y="1490" class="msea" text-anchor="middle" font-style="italic" fill="#5A6E8C">Đảo Miền Trung</text>'
    +'<text x="305" y="2158" class="msea" text-anchor="middle" font-style="italic" fill="#5A6E8C">Đảo Tây Nam</text>'
    +'<text x="612" y="2138" class="msea" text-anchor="middle" font-style="italic" fill="#5A6E8C">Côn Đảo</text>'
    +'</g></svg>';
  return s;
}
function provRow(x,maxV,selCode,mapTotal){
  const pct=x.v/maxV,lv=pct>=0.6?MCOL.red:pct>=0.3?MCOL.amber:MCOL.ok;
  const b=document.createElement("button");
  b.type="button";b.className="prov-row"+(selCode===x.code?" sel":"");
  const t=span(x.name);t.title=x.name;
  const dot=span("");dot.className="legend-dot";dot.style.background=lv;t.prepend(dot);
  const vs=span(count.format(Math.round(x.v/1e9)));vs.className="pv";
  b.append(t,vs);
  b.title=money(x.v)+" tỷ · "+(mapTotal?amount.format(x.v/mapTotal*100):"0")+"% tổng · tồn lâu "+money(x.old)+" tỷ · "+x.ids.size+" kho";
  b.addEventListener("click",()=>{$("prov").value=$("prov").value===x.name?"":x.name;page=0;render();});
  return b;
}
function renderMap(provAgg){
  const byCode=new Map();let off=0;
  for(const [name,d] of provAgg){
    const c=vnCodeOf(name);
    if(!c){off+=d.v;continue;}
    const it=byCode.get(c)||{name:VN34.n[c]||name,code:c,v:0,old:0,ids:new Set()};
    it.v+=d.v;it.old+=d.old;for(const id of d.ids)it.ids.add(id);byCode.set(c,it);
  }
  const items=[...byCode.values()].sort((a,b)=>b.v-a.v);
  const maxV=items.reduce((m,x)=>Math.max(m,x.v),0)||1;
  const mapTotal=items.reduce((s,x)=>s+x.v,0);
  const provV=$("prov").value,selCode=vnCodeOf(provV);
  setOptions($("prov"),[["","Tất cả tỉnh"],...items.map(x=>[x.name,x.name+" · "+money(x.v)+" tỷ"])],provV);
  $("mapNote").textContent=(items.length+" / 34 tỉnh có dữ liệu · Tổng "+money(mapTotal)+" tỷ"+(off?" · "+money(off)+" tỷ chưa xác định tỉnh":"")+" · Bấm tỉnh trên bản đồ hoặc danh sách để lọc");
  const chips=[["#E03131","Cao nhất"],["#F76707","Trung bình"],["#2F9E44","Thấp"],["#E9EDF2","Không có dữ liệu"]];
  $("mapLegend").replaceChildren(...chips.map(([c,t])=>{const e=document.createElement("span");e.className="lchip";const i=document.createElement("i");i.style.background=c;e.append(i,span(t));return e;}));
  $("mapHolder").innerHTML=mapSvg(items,selCode,mapTotal);
  $("mapHolder").querySelectorAll("[data-p]").forEach(p=>{
    const go=()=>{const nm=VN34.n[p.getAttribute("data-p")];if(!nm)return;$("prov").value=$("prov").value===nm?"":nm;page=0;render();};
    p.addEventListener("click",go);
    p.addEventListener("keydown",e=>{if(e.key==="Enter"||e.key===" "){e.preventDefault();go();}});
  });
  $("provList").replaceChildren(...items.map(x=>provRow(x,maxV,selCode,mapTotal)));
}
const master = [
  {id:"V011",name:"Hòa Lạc",kind:"Tổng kho",region:"Khu vực 1"},
  {id:"V012",name:"Đà Nẵng",kind:"Tổng kho",region:"Khu vực 2"},
  {id:"V013",name:"Đồng Nai",kind:"Tổng kho",region:"Khu vực 3"},
  ...provinces.flatMap((group, r) => group.map((name, i) => ({id:"KT" + (r+1) + String(i+1).padStart(2,"0"),name,kind:"Kho tỉnh",region:"Khu vực "+(r+1)})))
];
const items = ["Cáp quang ADSS","Tủ nguồn AC","Module quang","Aptomat 63A","Bộ nguồn DC","Switch truy nhập","Dây nhảy quang","Ắc quy viễn thông","Thiết bị OLT","Hộp phối quang"];
const nganhDemo = {"Cáp quang ADSS":"Cáp&PK","Tủ nguồn AC":"Cơ điện","Module quang":"Truyền dẫn","Aptomat 63A":"Cơ điện","Bộ nguồn DC":"Cơ điện","Switch truy nhập":"CNTT","Dây nhảy quang":"Cáp&PK","Ắc quy viễn thông":"Cơ điện","Thiết bị OLT":"Mạng lõi","Hộp phối quang":"Cáp&PK"};
const dates = ["2026-10-31","2026-11-18"];
function makeDemo(totals, previous) {
  const weights = Array.from({length:1286}, (_, i) => ({
    warehouse: master[(i * 13 + Math.floor(i / 19)) % master.length],
    age: (i + (previous && i % 17 === 0 ? 5 : 0)) % 6,
    nt: i % 23 === 7,
    weight: 4 + (i * 113 % 230)
  }));
  const sums = totals.map((_, age) => weights.filter(x => x.age === age).reduce((v,x) => v+x.weight,0));
  const cumulative = [0,0,0,0,0,0];
  return weights.map(({warehouse,age,nt,weight},i) => {
    const prior = cumulative[age];
    const weighted = (n) => Math.round(n / sums[age] * totals[age]);
    cumulative[age] += weight;
    return {...warehouse, kind:nt?"Kho nhà thầu":warehouse.kind, code:"VT-"+String(i+1).padStart(5,"0"), item:items[i%items.length],
      nganh:nganhDemo[items[i%items.length]]||"",
      age, quantity:1+(i*19%480), value:(weighted(cumulative[age])-weighted(prior))*1000000};
  });
}
const snapshots = new Map([
  [dates[0],{demo:true, rows:makeDemo([500000,340000,230000,414500,216400,111800],true)}],
  [dates[1],{demo:true, rows:makeDemo([540000,350000,188500,408400,221800,133900],false)}]
]);
let page=0, visible=[], nganhVisible=[];
const pageSize=12;
const sum = (rows) => rows.reduce((result,row) => result + row.value,0);
const money = (v) => count.format(Math.round(v/1e9));
const prettyDate = (v) => v.split("-").reverse().join("/");
const compact = (v) => v.normalize("NFD").replace(/\p{Diacritic}/gu,"").toLowerCase().replaceAll("đ","d").trim();
function option(value, label) {return new Option(label,value);}
function setOptions(el, values, preferred) {
  el.replaceChildren(...values.map(([v,l]) => option(v,l)));
  if (values.some(x => x[0] === preferred)) el.value=preferred;
}
function setDates(selected, comparison) {
  const all = [...snapshots.keys()].sort().reverse().map(d => [d,prettyDate(d)]);
  setOptions($("period"),all,selected);
  setOptions($("compare"),[["","Không so sánh"],...all.filter(x=>x[0]!==$("period").value)],comparison);
}
function resetFilters() {
  for (const id of ["kind","region","warehouse","age","ageNganh","query","prov"]) $(id).value="";
  page=0;
}
function allowedKind(row) {
  return (!$("kind").value || row.kind===$("kind").value) && (!$("region").value || row.region===$("region").value);
}
function allowed(row) {return allowedKind(row) && (!$("warehouse").value || row.id===$("warehouse").value);}
function bar(value,max,color) {
  const track=document.createElement("span");
  track.className="track";
  const fill=document.createElement("i");
  fill.style.width=(max ? value/max*100 : 0)+"%";
  fill.style.background=color;
  track.append(fill);
  return track;
}
function span(text) {const e=document.createElement("span");e.textContent=text;return e;}
function buttonRow(className,label,value,max,color,stat,onClick) {
  const b=document.createElement("button");
  b.type="button";
  b.className=className;
  const title=span(label);
  title.title=label;
  if (className==="age-row") {
    const dot=span("");
    dot.className="legend-dot";
    dot.style.background=color;
    title.prepend(dot);
  }
  b.append(title,bar(value,max,color),span(stat));
  b.title=label+" — "+money(value)+" tỷ"+(className==="age-row"?" ("+stat+")":"");
  b.addEventListener("click",onClick);
  return b;
}
function render() {
  const snap=snapshots.get($("period").value);
  const comparison=snapshots.get($("compare").value);
  const kindV=$("kind").value,regionV=$("region").value,whV=$("warehouse").value,ageV=$("age").value,provV=$("prov").value,selCode=provV?vnCodeOf(provV):"";
  const whMap=new Map();
  const buckets=[0,0,0,0,0,0],skus=new Set(),locs=new Set(),facT=new Set(),facP=new Set(),facN=new Set(),oldBy=new Map(),provAgg=new Map();
  let total=0,nt=0;
  const ngV=$("ageNganh").value;
  const query=compact($("query").value);
  visible=[];nganhVisible=[];
  for(const r of snap.rows){
    if((kindV&&r.kind!==kindV)||(regionV&&r.region!==regionV))continue;
    let pv=provAgg.get(r.name);
    if(!pv){pv={v:0,old:0,ids:new Set()};provAgg.set(r.name,pv);}
    pv.v+=r.value;if(r.age===5)pv.old+=r.value;pv.ids.add(r.id);
    if(provV&&(r._pc||(r._pc=vnCodeOf(r.name)))!==selCode)continue;
    if(!whMap.has(r.id))whMap.set(r.id,{id:r.id,name:r.name,kind:r.kind});
    if(whV&&r.id!==whV)continue;
    total+=r.value;
    buckets[r.age]+=r.value;
    skus.add(r.code);locs.add(r.id);
    if(r.kind==="Tổng kho")facT.add(r.id);else if(r.kind==="Kho nhà thầu"){facN.add(r.id);nt+=r.value;}else facP.add(r.id);
    if(r.age===5)oldBy.set(r.id,(oldBy.get(r.id)||0)+r.value);
    if(!ageV||String(r.age)===ageV){
      if(query){if(!r._s)r._s=compact((r.code||"")+" "+(r.item||""));if(r._s.includes(query))visible.push(r);}
      else visible.push(r);
    }
    if(!ngV||String(r.age)===ngV)nganhVisible.push(r);
  }
  visible.sort((a,b)=>b.value-a.value);nganhVisible.sort((a,b)=>b.value-a.value);
  const old=buckets[5];
  const warehouseOptions=[...whMap.values()].sort((a,b)=>a.name.localeCompare(b.name,"vi"));
  setOptions($("warehouse"),[["","Tất cả kho"],...warehouseOptions.map(w=>[w.id,w.name+" · "+w.id])],whV);
  const oldFilter=ageV==="5";
  $("mode").textContent=snap.demo?"Dữ liệu mô phỏng":"Dữ liệu đã nhập";
  $("scope").textContent=snap.demo?"03 tổng kho, 34 kho tỉnh và kho nhà thầu · Đơn vị giá trị tỷ đồng":"Số liệu theo các tệp đã nhập · Đơn vị giá trị tỷ đồng";
  $("total").textContent=money(total)+" tỷ";
  const delta=comparison?total-aggSum(comparison,kindV,regionV,whV,false):0;
  $("totalDelta").textContent=comparison?(delta>0?"+":"")+money(delta)+" tỷ so với "+prettyDate($("compare").value)+(snap.demo!==comparison.demo?" · Khác nguồn":""):"Theo ngày chốt và phạm vi lọc";
  $("totalDelta").className=comparison?(delta>0?"up":delta<0?"down":""):"";
  $("oldValue").textContent=money(old)+" tỷ";
  const oldDelta=comparison?old-aggSum(comparison,kindV,regionV,whV,true):0;
  $("oldHint").textContent=(total?amount.format(old/total*100):"0")+"% tổng tồn · "+(comparison?(oldDelta>0?"+":"")+money(oldDelta)+" tỷ so với kỳ trước":oldFilter?"Bấm để bỏ lọc":"Bấm để xem chi tiết");
  $("oldToggle").setAttribute("aria-pressed",String(oldFilter));
  $("ntValue").textContent=money(nt)+" tỷ";
  $("ntHint").textContent=(total?amount.format(nt/total*100):"0")+"% tổng tồn · "+facN.size+" kho · bấm để lọc";
  $("ntToggle").setAttribute("aria-pressed",String(kindV==="Kho nhà thầu"));
  $("skus").textContent=count.format(skus.size);
  $("locations").textContent=count.format(locs.size);
  $("facilities").textContent=facT.size+" tổng kho · "+facP.size+" kho tỉnh"+(facN.size?" · "+facN.size+" kho nhà thầu":"");
  renderMap(provAgg);
  $("stack").replaceChildren(...buckets.map((v,i)=>{
    const part=span("");
    part.style.width=(total?v/total*100:0)+"%";
    part.style.background=colors[i];
    part.title=ages[i]+" — "+money(v)+" tỷ"+(total?" ("+amount.format(v/total*100)+"%)":"");
    return part;
  }));
  $("ages").replaceChildren(...buckets.map((v,i)=>buttonRow("age-row",ages[i],v,total,colors[i],(total?amount.format(v/total*100):"0")+"%",()=>{
    $("age").value=$("age").value===String(i)?"":String(i);
    page=0; render();
    if(i===5)$("detailBox").scrollIntoView({behavior:"smooth",block:"start"});
  })));
  const ranked=[...oldBy].filter(([,v])=>v>0).sort((a,b)=>b[1]-a[1]).slice(0,5);
  $("ranking").replaceChildren(...(ranked.length?ranked.map(([id,value])=>{
    const w=warehouseOptions.find(x=>x.id===id);
    return buttonRow("chart-row",w.name,value,ranked[0][1],colors[5],money(value),()=>{
      $("warehouse").value=$("warehouse").value===id?"":id;
      $("age").value="5"; page=0; render();
    });
  }):[span("Không có tồn từ 3 năm trong phạm vi lọc.")]));
  $("nganhDetails").textContent="Sắp xếp theo giá trị tồn giảm dần";
  renderTable();renderNganh();
}
function aggSum(s,kv,rv,wv,onlyOld){
  let t=0;
  for(const r of s.rows){
    if((kv&&r.kind!==kv)||(rv&&r.region!==rv)||(wv&&r.id!==wv))continue;
    if(!onlyOld||r.age===5)t+=r.value;
  }
  return t;
}
function renderTable() {
  const start=page*pageSize,end=Math.min(start+pageSize,visible.length);
  const rows=visible.slice(start,end).map(r=>{
    const tr=document.createElement("tr");
    const tds=[r.code||"—",r.item||"—",r.nganh||"—",(r.name+" · "+r.id).toUpperCase()].map(v=>{
      const td=document.createElement("td");td.textContent=v;return td;
    });
    const badge=document.createElement("td");const b=span(ages[r.age]);b.className="badge"+(r.age===5?" warn":"");badge.append(b);
    const qty=document.createElement("td");qty.className="num";qty.textContent=count.format(r.quantity||0);
    const val=document.createElement("td");val.className="num";val.textContent=money(r.value);
    tr.append(...tds,badge,qty,val);
    return tr;
  });
  if (!rows.length) {const tr=document.createElement("tr");const td=document.createElement("td");td.colSpan=7;td.textContent="Không có vật tư khớp bộ lọc.";tr.append(td);rows.push(tr);}
  $("rows").replaceChildren(...rows);
  $("count").textContent=visible.length?"1–"+end+" / "+count.format(visible.length)+" dòng":"Không có vật tư khớp bộ lọc.";
  $("prev").disabled=page===0;$("next").disabled=end>=visible.length;
  $("export").disabled=!visible.length;
}
function renderNganh() {
  const groups=new Map();
  for(const r of nganhVisible){
    const key=r.nganh||"";
    const g=groups.get(key)||{name:key||"Chưa phân ngành",qty:0,v:0};
    g.qty+=r.quantity||0;g.v+=r.value;groups.set(key,g);
  }
  const items=[...groups.values()].sort((a,b)=>b.v-a.v);
  const top=items.slice(0,5);
  const rows=top.map(g=>{
    const tr=document.createElement("tr");
    for (const [i,v] of [g.name,count.format(g.qty),money(g.v)].entries()) {
      const td=document.createElement("td");
      td.textContent=v;
      if(i>0) td.className="num";
      tr.append(td);
    }
    return tr;
  });
  if (!rows.length) {const tr=document.createElement("tr");const td=document.createElement("td");td.colSpan=3;td.textContent="Không có vật tư khớp bộ lọc.";tr.append(td);rows.push(tr);}
  $("nganhRows").replaceChildren(...rows);
  const tsum=nganhVisible.reduce((s,r)=>s+r.value,0);
  $("nganhDetails").textContent="Top 5 nhóm ngành giá trị cao nhất"+($("ageNganh").value?" — "+ages[+$("ageNganh").value]:"")+" · "+count.format(nganhVisible.length)+" dòng vật tư · "+money(tsum)+" tỷ";
}
const columns=["ma_kho","ten_kho","loai_kho","khu_vuc","ma_vat_tu","ten_vat_tu","ngay_nhap","so_luong","gia_tri_vnd"];
function download(filename,rows) {
  const csv=rows.map(row=>row.map(v=>{
    const safe=typeof v==="string"&&/^\s*[=+\-@]/.test(v)?"'"+v:String(v);
    return '"'+safe.replaceAll('"','""')+'"';
  }).join(";")).join("\r\n");
  const url=URL.createObjectURL(new Blob(["\ufeffsep=;\r\n",csv],{type:"text/csv;charset=utf-8"}));
  const a=document.createElement("a");
  a.href=url;a.download=filename;a.click();
  setTimeout(()=>URL.revokeObjectURL(url),1000);
}
function parseCsv(text) {
  text=text.replace(/^\ufeff/,"");
  const setting=text.match(/^sep=([;,\t])\r?\n/i);
  if(setting) text=text.slice(setting[0].length);
  const header=text.split(/\r?\n/,1)[0];
  const sep=setting?.[1] ?? (header.includes(";")?";":header.includes("\t")?"\t":",");
  const rows=[];let row=[],field="",quoted=false;
  for(let i=0;i<text.length;i++) {
    const ch=text[i];
    if(ch==='"' && quoted && text[i+1]==='"') {field+='"';i++;}
    else if(ch==='"') quoted=!quoted;
    else if(!quoted && ch===sep) {row.push(field);field="";}
    else if(!quoted && (ch==="\n"||ch==="\r")) {
      if(ch==="\r"&&text[i+1]==="\n") i++;
      row.push(field);rows.push(row);row=[];field="";
    } else field+=ch;
  }
  if(quoted) throw Error("Tệp CSV có ô chứa dấu ngoặc kép chưa đóng.");
  row.push(field);rows.push(row);
  return rows;
}
function xmlText(s) {
  if(s.indexOf("&")<0&&s.indexOf("<![CDATA[")<0)return s;
  return s.replace(/<!\[CDATA\[([\s\S]*?)\]\]>/g,"$1")
    .replace(/&#x([0-9a-fA-F]+);/g,(m,h)=>String.fromCodePoint(parseInt(h,16)))
    .replace(/&#([0-9]+);/g,(m,d)=>String.fromCodePoint(+d))
    .replace(/&lt;/g,"<").replace(/&gt;/g,">").replace(/&quot;/g,'"').replace(/&apos;/g,"'").replace(/&amp;/g,"&");
}
function parseSharedFast(source) {
  if(source.indexOf("<x:")>=0)return null;
  const out=[];const siRe=/<si\b[^>]*>([\s\S]*?)<\/si\s*>|<si\b[^>]*\/>/g;let m;
  while((m=siRe.exec(source))){
    let body=m[1]??"";if(body.indexOf("<rPh")>=0)body=body.replace(/<rPh\b[\s\S]*?<\/rPh\s*>/g,"");
    let s="",t;const tRe=/<t(?:\s[^>]*)?>([\s\S]*?)<\/t\s*>|<t(?:\s[^>]*)?\/>/g;
    while((t=tRe.exec(body)))s+=t[1]??"";
    out.push(xmlText(s));
  }
  return out;
}
function parseSheetFast(source,shared) {
  if(source.indexOf("<x:")>=0)return null;
  const rows=[];const rowRe=/<row\b([^>]*?)(?:\/>|>([\s\S]*?)<\/row\s*>)/g;let m;
  while((m=rowRe.exec(source))){
    const attrs=m[1]||"",body=m[2]??"",result=[];
    let cm;const cellRe=/<c\b([^>]*?)(?:\/>|>([\s\S]*?)<\/c\s*>)/g;
    while((cm=cellRe.exec(body))){
      const a=cm[1]||"",inner=cm[2]??"";
      const cl=(/\br="([A-Z]+)\d+"/.exec(a)||[])[1];
      const index=cl?[...cl].reduce((n,c)=>n*26+c.charCodeAt(0)-64,0)-1:result.length;
      const type=(/\bt="([^"]*)"/.exec(a)||[])[1];
      if(type==="inlineStr"){
        let is=inner;if(is.indexOf("<rPh")>=0)is=is.replace(/<rPh\b[\s\S]*?<\/rPh\s*>/g,"");
        let s="";const tRe=/<t(?:\s[^>]*)?>([\s\S]*?)<\/t\s*>|<t(?:\s[^>]*)?\/>/g;let t;
        while((t=tRe.exec(is)))s+=t[1]??"";
        result[index]=xmlText(s);
      }else{
        const vm=/<v(?:\s[^>]*)?>([\s\S]*?)<\/v\s*>/.exec(inner);
        const raw=vm?vm[1]:"";
        result[index]=type==="s"?(shared[Number(raw)]??""):xmlText(raw);
      }
    }
    rows.push(result);
  }
  return rows;
}
async function parseXlsx(file) {
  const bytes=new Uint8Array(await file.arrayBuffer());
  const view=new DataView(bytes.buffer);
  const u16=(i)=>view.getUint16(i,true), u32=(i)=>view.getUint32(i,true);
  let end=bytes.length-22;
  while(end>=Math.max(0,bytes.length-65557) && u32(end)!==0x06054b50) end--;
  if(end<Math.max(0,bytes.length-65557)) throw Error("Tệp .xlsx không hợp lệ.");
  const decoder=new TextDecoder(), entries=new Map();
  let cursor=u32(end+16);
  for(let i=0;i<u16(end+10);i++) {
    if(u32(cursor)!==0x02014b50) throw Error("Không đọc được cấu trúc tệp .xlsx.");
    const length=u16(cursor+28);
    entries.set(decoder.decode(bytes.subarray(cursor+46,cursor+46+length)),{
      method:u16(cursor+10), size:u32(cursor+20), length:u32(cursor+24), offset:u32(cursor+42)});
    cursor+=46+length+u16(cursor+30)+u16(cursor+32);
  }
  async function part(name) {
    if(!entries.has(name)) return null;
    const {method,size,offset}=entries.get(name);
    const start=offset+30+u16(offset+26)+u16(offset+28);
    if(method!==0&&method!==8) throw Error("Kiểu nén Excel chưa được hỗ trợ.");
    const blob=new Blob([bytes.subarray(start,start+size)]);
    return method===0?await blob.text():await new Response(blob.stream().pipeThrough(new DecompressionStream("deflate-raw"))).text();
  }
  async function xmlDom(name) {
    const source=await part(name);
    if(source===null) return null;
    const doc=new DOMParser().parseFromString(source,"application/xml");
    if(doc.querySelector("parsererror")) throw Error("Dữ liệu XML trong tệp Excel không hợp lệ.");
    return doc;
  }
  const info=await xmlDom("xl/workbook.xml"), rel=await xmlDom("xl/_rels/workbook.xml.rels");
  if(!info) throw Error("Không đọc được tệp .xlsx.");
  const tags=(node,name)=>[...(node?.getElementsByTagNameNS("*",name)??[])];
  const joinText=(node)=>tags(node,"t").filter(el=>el.parentElement.localName!=="rPh").map(el=>el.textContent).join("");
  const mapRow=(row)=>{
    const result=[];
    for(const cell of tags(row,"c")) {
      const letters=cell.getAttribute("r")?.match(/^[A-Z]+/)?.[0];
      const index=letters?[...letters].reduce((n,c)=>n*26+c.charCodeAt(0)-64,0)-1:result.length;
      const type=cell.getAttribute("t"), raw=tags(cell,"v")[0]?.textContent??"";
      result[index]=type==="s"?(shared[Number(raw)]??""):type==="inlineStr"?joinText(cell):raw;
    }
    return result;
  };
  let shared=null;
  const stringsSource=await part("xl/sharedStrings.xml");
  if(stringsSource!==null){try{shared=parseSharedFast(stringsSource);}catch(e){shared=null;}}
  if(shared===null)shared=tags(await xmlDom("xl/sharedStrings.xml"),"si").map(joinText);
  const date1904=info?.getElementsByTagNameNS("*","workbookPr")[0]?.getAttribute("date1904")==="1";
  const relMap=new Map(tags(rel,"Relationship").map(r=>[r.getAttribute("Id"),r.getAttribute("Target")]));
  const sheets=[];
  for(const sh of tags(info,"sheet")) {
    const rid=sh.getAttribute("r:id"), target=rid?relMap.get(rid):null;
    const sheetPath=target?new URL(target,"https://workbook.invalid/xl/workbook.xml").pathname.slice(1):"";
    let rows=null;
    if(sheetPath){
      const src=await part(sheetPath);
      if(src!==null){try{rows=parseSheetFast(src,shared);}catch(e){rows=null;}}
      if(rows===null){const doc=await xmlDom(sheetPath);rows=doc?tags(doc,"row").map(mapRow):null;}
    }
    if(rows===null)continue;
    sheets.push({name:sh.getAttribute("name")||("Sheet"+(sheets.length+1)),rows});
  }
  if(!sheets.length) throw Error("Không tìm thấy trang tính nào trong tệp.");
  return {date1904, sheets};
}
function validDate(value,date1904=false) {
  if(/^\d{4,5}(\.\d+)?$/.test(value)) {
    const base = date1904 ? Date.UTC(1904,0,1) : Date.UTC(1899,11,30);
    value=new Date(base+Math.floor(Number(value))*86400000).toISOString().slice(0,10);
  }
  const vn=value.match(/^(\d{1,2})\/(\d{1,2})\/(\d{4})$/);
  if(vn) value=vn[3]+"-"+vn[2].padStart(2,"0")+"-"+vn[1].padStart(2,"0");
  if(!/^\d{4}-\d{2}-\d{2}$/.test(value)) return "";
  const parsed=new Date(value);
  return Number.isFinite(+parsed)&&parsed.toISOString().slice(0,10)===value?value:"";
}
function ageAt(received,date) {
  const years=Number(date.slice(0,4))-Number(received.slice(0,4))-(date.slice(5)<received.slice(5)?1:0);
  return Math.min(years,3);
}
function validateImport(input, date, date1904, warehouses=new Map()) {
  const nonempty=input.filter(row=>row.some(c=>String(c??"").trim()));
  if(nonempty.length<2) throw Error("Tệp phải có dòng tiêu đề và ít nhất một dòng dữ liệu.");
  const [header,...rows]=nonempty;
  const indices=columns.map(c=>header.findIndex(h=>String(h??"").trim().toLowerCase()===c));
  const missing=columns.filter((_,i)=>indices[i]<0);
  if(missing.length) throw Error("Thiếu cột "+missing.join(", ")+". Hãy dùng tệp mẫu.");
  return rows.map((row,i)=>{
    const [id,name,kind,region,code,item,inputDate,qty,price]=indices.map(index=>String(row[index]??"").trim());
    const fail=(why)=>{throw Error("Dòng dữ liệu "+(i+1)+" · "+why);};
    if(!/^[\p{L}\d_-]+$/u.test(id)||!name||!code||!item) fail("Kiểm tra mã kho, tên kho, mã và tên vật tư.");
    if(!["Tổng kho","Kho tỉnh","Kho nhà thầu"].includes(kind)||!["Khu vực 1","Khu vực 2","Khu vực 3"].includes(region)) fail("Loại kho hoặc khu vực không hợp lệ.");
    const warehouse=[name,kind,region].join("|");
    if(warehouses.has(id)&&warehouses.get(id)!==warehouse) fail("Thông tin cùng mã kho không nhất quán.");
    warehouses.set(id,warehouse);
    const received=validDate(inputDate,date1904);
    if(!received||received>date) fail("Ngày nhập phải hợp lệ và không sau ngày chốt.");
    const quantity=Number(qty),value=Number(price);
    if(!qty||!price||!Number.isFinite(quantity)||!Number.isSafeInteger(value)||quantity<0||value<0) fail("Số lượng phải không âm và giá trị phải là số nguyên VND không âm. Bỏ dấu phân cách hàng nghìn.");
    return {id,name,kind,region,code,item,age:ageAt(received,date),quantity,value};
  });
}
/* ===== Nạp file SAP gốc (ZIM nhiều sheet TC_xxx / MB52 + Thông tin phụ trợ) — port từ tool VTNet Tổng hợp tồn kho ===== */
const SAP=(function(){
  const KINDS={ct:{t:"Dữ liệu tồn kho của các tỉnh",h:"ZIM nhiều sheet TC_xxx (+Tổng hợp) hoặc MB52 tiếng Anh — nhiều file cùng kỳ tự gộp"},pt:{t:"Thông tin phụ trợ",h:"Plant → Tỉnh → Khu vực (không bắt buộc — thiếu thì dùng sheet Tổng hợp)"},ng:{t:"Ngành hàng",h:"Bảng MÃ SAP → Ngành hàng (không bắt buộc — thiếu thì cột ngành để trống)"}};
  const EDGES=[90,180,365,730,1095];
  const NT_RE=/^[VN]99[89]$/;
  const fold=(v)=>String(v??"").normalize("NFD").replace(/\p{Diacritic}/gu,"").replace(/đ/g,"d").replace(/\s+/g," ").trim().toLowerCase();
  const num=(v)=>typeof v==="number"?v:v==null||v===""?NaN:parseFloat(String(v).replace(/,/g,""));
  const sapKey=(v)=>v==null?"":typeof v==="number"?String(Math.round(v)):String(v).trim().replace(/\.0+$/,"");
  const esc=(s)=>String(s??"").replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;");
  const pad2=(n)=>("0"+n).slice(-2);
  const sz=(b)=>b>=1048576?(b/1048576).toFixed(1)+" MB":Math.max(1,Math.round(b/1024))+" KB";
  const isoOf=(d)=>d.getUTCFullYear()+"-"+pad2(d.getUTCMonth()+1)+"-"+pad2(d.getUTCDate());
  const tick=()=>new Promise(r=>setTimeout(r,15));
  const titleVN=(s)=>String(s||"").toLowerCase().replace(/(^|[\s.\-\/(])(\p{L})/gu,(m,a,b)=>a+b.toUpperCase());
  function regionOf(kv){const m=/(\d)/.exec(String(kv||""));return m&&+m[1]>=1&&+m[1]<=3?"Khu vực "+m[1]:String(kv||"").trim()?"Khu vực khác":"";}
  const CTH={ma:["ma vat tu","ma vt","material"],ten:["ten vat tu","material description"],sl:["so luong","quantity"],kho:["kho","warehouse location"],vt:["vi tri kho","storage location"],gt:["thanh tien","amount"],ngay:["ngay nhap cuoi","last gr date"],tuoi:["so ngay ton","days in storage"]};
  function ctHeader(a){
    const c={};
    for(let i=0;i<a.length;i++){const f=fold(a[i]);if(!f)continue;for(const k in CTH)if(c[k]===undefined&&CTH[k].some(x=>f===x||f.startsWith(x)))c[k]=i;}
    return c.ma!==undefined&&c.gt!==undefined?c:null;
  }
  function parseCT(book){
    const recs=[],summary={};
    for(const sh of book.sheets){
      const nm=fold(sh.name);
      if(/^tong hop/.test(nm)){
        const cc={};let h=-1;
        sh.rows.forEach((a,i)=>{if(h<0&&a&&a.some(x=>fold(x)==="plant")){h=i;a.forEach((x,j)=>{cc[fold(x)]=j;});}});
        if(h>=0)sh.rows.slice(h+1).forEach(a=>{
          if(!a||!a[cc.plant])return;const p=sapKey(a[cc.plant]).toUpperCase();
          if(!/^[VN]\d{3}$/.test(p))return;
          summary[p]={tinh:a[cc.tinh],kv:a[cc["khu vuc"]]};
        });
        continue;
      }
      let cols=null,rno=0;
      for(const a of sh.rows){
        rno++;
        if(!cols){if(rno>15)break;const c=a?ctHeader(a):null;if(c)cols=c;continue;}
        const ma=a?a[cols.ma]:undefined,gt=a?num(a[cols.gt]):NaN;
        const blank=ma===undefined||ma===null||String(ma).trim()==="";
        if(blank){
          if(!isFinite(gt))continue;
          if(a.some(x=>typeof x==="string"&&/tong cong|^tong$/.test(fold(x))))continue;
        }
        const kho=cols.kho!==undefined?String(a[cols.kho]??"").trim().toUpperCase():"";
        const plant=/^[VN]\d{3}$/.test(kho)?kho:((/([VN]\d{3})/i.exec(sh.name)||[])[1]||"").toUpperCase();
        if(!/^[VN]\d{3}$/.test(plant))continue;
        const ngayRaw=cols.ngay!==undefined?num(a[cols.ngay]):NaN;
        const vtRaw=cols.vt!==undefined?sapKey(a[cols.vt]).toUpperCase():"";
        const tenTxt=fold(cols.ten!==undefined?a[cols.ten]:"");
        const fm=fold(ma);
        if((fm===""||fm.charCodeAt(0)===116)&&/^(tong( cong)?|tong so|total|grand total)$/.test(fm))continue;
        if(tenTxt.charCodeAt(0)===116&&/^(tong( cong)?|tong so|total|grand total)$/.test(tenTxt))continue;
        recs.push({p:plant,ma:blank?"":sapKey(ma),ten:cols.ten!==undefined?a[cols.ten]:undefined,
          sl:cols.sl!==undefined&&isFinite(num(a[cols.sl]))?num(a[cols.sl]):0,gt:isFinite(gt)?gt:0,
          tuoi:cols.tuoi!==undefined?num(a[cols.tuoi]):NaN,
          ngay:Number.isFinite(ngayRaw)?ngayRaw+(book.date1904?1462:0):NaN,vt:vtRaw});
      }
    }
    if(!recs.length)throw Error("Không tìm thấy dữ liệu tồn kho (cần cột \"Mã vật tư\" và \"Thành tiền\").");
    return {recs,summary};
  }
  function parsePT(book){
    const sh=book.sheets.filter(s=>fold(s.name).includes("phu tro"))[0]||book.sheets[0];
    const rows=sh.rows,out={plants:{},warns:[]};
    let pr=-1,cP=-1,cT=-1,cK=-1;
    for(let i=0;i<Math.min(rows.length,8)&&pr<0;i++){
      const a=rows[i]||[];
      for(let j=0;j<a.length;j++)if(fold(a[j])==="plant"){pr=i;cP=j;}
      if(pr===i)a.forEach((x,j)=>{const f=fold(x);if(f==="tinh")cT=j;else if(f==="khu vuc")cK=j;});
    }
    let cMa=-1,cL=-1;
    for(let i=0;i<Math.min(rows.length,8);i++){
      const a=rows[i]||[];
      for(let j=0;j<a.length;j++){const f=fold(a[j]);if(f==="ma kho")cMa=j;else if(f==="loai kho")cL=j;}
    }
    if(cMa>=0&&cL>=0){
      for(let i=1;i<rows.length;i++){
        const r=rows[i]||[],ma=String(r[cMa]??"").trim(),lo=fold(r[cL]);
        const ml=/(?:^|[^a-z0-9])([VN]\d{3})(?![a-z0-9])/i.exec(lo);
        const code=ml?ml[1].toUpperCase():(/^[VN]\d{3}$/i.test(ma)?ma.toUpperCase():null);
        if(code&&lo.includes("nha thau")){if(!out.plants[code])out.plants[code]={tinh:"",kv:""};out.plants[code].nt=true;}
      }
    }
    if(pr<0||cT<0){out.warns.push("File Thông tin phụ trợ thiếu bảng Plant / Tỉnh / Khu vực — dùng sheet Tổng hợp của file tồn kho.");return out;}
    for(let i=pr+1;i<rows.length;i++){
      const r=rows[i]||[],p=r[cP];
      if(p&&/^[VN]\d{3}$/i.test(String(p).trim())){
        const code=String(p).trim().toUpperCase(),prev=out.plants[code];
        out.plants[code]={tinh:String(r[cT]??"").trim(),kv:cK>=0?String(r[cK]??"").trim():"",nt:prev&&prev.nt===true};
      }
    }
    return out;
  }
  function parseNG(book){
    const sh=book.sheets.filter(s=>fold(s.name).includes("nganh hang"))[0]||book.sheets[0];
    const map=new Map();let cM=-1,cN=-1,n=0;
    for(let i=0;i<Math.min(sh.rows.length,50000);i++){
      const a=sh.rows[i]||[];
      if(cM<0){
        if(i>10)break;
        a.forEach((x,j)=>{const f=fold(x);if(f==="ma sap")cM=j;else if(f==="nganh hang"&&cN<0)cN=j;});
        continue;
      }
      const k=sapKey(a[cM]),v=a[cN]===undefined||a[cN]===null?"":String(a[cN]).trim();
      if(!k||!v)continue;
      if(!map.has(k)){map.set(k,v);n++;}
    }
    if(cM<0||cN<0)throw Error('File Ngành hàng thiếu cột "MÃ SAP" hoặc "Ngành hàng".');
    return {map,rows:n};
  }
  function classify(book){
    const names=book.sheets.map(s=>fold(s.name));
    if(names.some(n=>/^tc[._ ]/.test(n))||names.some(n=>/^tong hop/.test(n)))return "ct";
    if(names.some(n=>n.includes("phu tro")))return "pt";
    if(names.some(n=>n.includes("nganh hang")))return "ng";
    if(names.some(n=>n.includes("th_tinh")||n.includes("th tinh")))return "prev";
    for(let i=0;i<Math.min(3,book.sheets.length);i++){
      const flat=[];
      (book.sheets[i].rows.slice(0,8)).forEach(r=>(r||[]).forEach(c=>flat.push(fold(c))));
      const has=(x)=>flat.includes(x);
      if(has("ma sap")&&has("nganh hang"))return "ng";
      if(has("ma vat tu")&&has("thanh tien"))return "ct";
      if(has("material")&&has("amount"))return "ct";
      if(has("plant")&&has("tinh")&&has("khu vuc"))return "pt";
      if(flat.some(x=>/^ton kho ngay \d/.test(x)))return "prev";
    }
    return null;
  }
  function guessDate(recs){
    const cnt={};let n=0;
    for(let i=0;i<recs.length&&n<20000;i++){
      const r=recs[i];
      if(!Number.isFinite(r.ngay)||!Number.isFinite(r.tuoi)||r.tuoi>36500)continue;
      const d=Math.round(r.ngay+r.tuoi);cnt[d]=(cnt[d]||0)+1;n++;
    }
    let b=0,bd=0;for(const k in cnt)if(cnt[k]>b){b=cnt[k];bd=+k;}
    return bd?new Date(Date.UTC(1899,11,30)+bd*864e5):null;
  }
  function mkDate(y,m,d){y=+y;m=+m;d=+d;if(y<2000||y>2100||m<1||m>12||d<1||d>31)return null;const t=new Date(Date.UTC(y,m-1,d));return t.getUTCMonth()===m-1?t:null;}
  function dateFromText(s){
    let m;s=String(s||"");
    if((m=/(?:^|\D)(\d{4})[-._\/](\d{1,2})[-._\/](\d{1,2})(?!\d)/.exec(s))){const a=mkDate(m[1],m[2],m[3]);if(a)return a;}
    if((m=/(?:^|\D)(\d{1,2})[-._\/](\d{1,2})[-._\/](\d{4})(?!\d)/.exec(s))){const b=mkDate(m[3],m[2],m[1]);if(b)return b;}
    if((m=/(?:^|\D)(\d{2})(\d{2})(\d{4})(?!\d)/.exec(s))){const c=mkDate(m[3],m[2],m[1]);if(c)return c;}
    if((m=/(?:^|\D)(\d{4})(\d{2})(\d{2})(?!\d)/.exec(s))){const e=mkDate(m[1],m[2],m[3]);if(e)return e;}
    if((m=/(?:^|\D)(\d{1,2})[-._\/](\d{1,2})[-._\/](\d{2})(?!\d)/.exec(s))){const f=mkDate(2000+ +m[3],m[2],m[1]);if(f)return f;}
    return null;
  }
  function dateFromPath(f){
    const path=f.webkitRelativePath||f.name,seg=path.split("/"),nm=seg.pop();
    let d;if((d=dateFromText(nm)))return{d,src:"tên file"};
    for(let i=seg.length-1;i>=0;i--)if((d=dateFromText(seg[i])))return{d,src:"tên thư mục \""+seg[i]+"\""};
    return null;
  }
  const tinhLabel=(t)=>{t=String(t||"").trim();return /^[A-Za-z]{2,4}$/.test(t)?t.toUpperCase():titleVN(t);};
  function rowsFromReps(recs,plants,summary,d,noDateOld,ng){
    const repSerial=Math.round(d.getTime()/864e5)+25569,out=[],skipped={};
    for(const r of recs){
      if(!/^[VN]\d{3}$/.test(r.p)){skipped[r.p||"?"]=(skipped[r.p||"?"]||0)+1;continue;}
      const pl=plants[r.p]||(summary&&summary[r.p]?{tinh:summary[r.p].tinh,kv:summary[r.p].kv}:null);
      let age=r.tuoi;
      if((!Number.isFinite(age)||age>36500)&&Number.isFinite(r.ngay))age=repSerial-r.ngay;
      if(Number.isFinite(age)&&age<0)age=0;
      let b;
      if(!Number.isFinite(age)||age>36500)b=noDateOld?5:0;
      else{b=0;while(b<EDGES.length&&age>=EDGES[b])b++;}
      const isNT=NT_RE.test(r.vt||"")||NT_RE.test(r.p)||(pl&&pl.nt===true);
      out.push({id:r.p,name:tinhLabel(pl&&pl.tinh?pl.tinh:r.p),kind:isNT?"Kho nhà thầu":"Kho tỉnh",region:regionOf(pl&&pl.kv),code:r.ma||"(không mã)",item:(r.ten!=null&&String(r.ten).trim())||r.ma||"(không mã)",nganh:ng&&r.ma?ng.get(r.ma)||"":"",age:b,quantity:Number.isFinite(r.sl)?r.sl:0,value:r.gt});
    }
    return {rows:out,skipped};
  }
  function resolveDate(o,hint,hintSrc,recs){
    if(o.date){const p=o.date.split("-");return{d:new Date(Date.UTC(+p[0],+p[1]-1,+p[2])),note:"ngày nhập tay"};}
    const gd=guessDate(recs);
    for(const w of(o.mode==="name"?["h","g"]:["g","h"])){
      if(w==="h"&&hint)return{d:hint,note:"lấy từ "+(hintSrc||"tên file/thư mục")};
      if(w==="g"&&gd)return{d:gd,note:"đọc từ nội dung file (Ngày nhập cuối + Số ngày tồn)"};
    }
    const n=new Date();return{d:new Date(Date.UTC(n.getFullYear(),n.getMonth(),n.getDate())),note:"ngày hôm nay"};
  }
  const bookCache=new Map();
  async function openBook(f){
    const sig=(f.webkitRelativePath||f.name)+"|"+f.size+"|"+f.lastModified;
    if(bookCache.has(sig))return bookCache.get(sig);
    const r=await parseXlsx(f);
    const book={name:f.name,path:f.webkitRelativePath||f.name,size:f.size,sheets:r.sheets,date1904:r.date1904};
    if(bookCache.size>40)bookCache.delete(bookCache.keys().next().value);
    bookCache.set(sig,book);
    return book;
  }
  function logLine(msg,cls){const l=$("impLog");l.hidden=false;const d=document.createElement("div");if(cls)d.className=cls;d.textContent=msg;l.append(d);l.scrollTop=l.scrollHeight;}
  function impDoneShow(txt){
    $("impDoneTxt").innerHTML="✅ <b>Nhập xong!</b> "+txt;
    $("impDone").classList.add("on");
    $("impDone").scrollIntoView({block:"nearest"});
    logLine("✓ HOÀN TẤT — "+txt.replace(/<[^>]+>/g,""),"ok");
  }
  function impDoneHide(){$("impDone").classList.remove("on");}
  const slots={ct:[],pt:null,ng:null,csv:[],tpl:[]};
  function clearSlots(){slots.ct=[];slots.pt=null;slots.ng=null;slots.csv=[];slots.tpl=[];slotRender();}
  function slotRender(){
    $("slots").innerHTML=["ct","pt","ng"].map((k,i)=>{
      const lst=k==="ct"?slots.ct:(slots[k]?[slots[k]]:[]),last=lst[lst.length-1];
      return '<div class="slot'+(lst.length?" ok":'')+'"><span class="no">'+(i+1)+'</span><div class="tx"><b>'+KINDS[k].t+'</b><small>'+(lst.length?((lst.length>1?lst.length+" file, tự gộp — ":"")+last.name+" · "+sz(last.size)):KINDS[k].h)+'</small></div><span class="st">'+(lst.length?"✓"+(lst.length>1?"×"+lst.length:""):"Chưa có")+'</span></div>';
    }).join("")+((slots.csv.length||slots.tpl.length)?'<div class="slot ok"><span class="no">4</span><div class="tx"><b>Tệp theo mẫu 9 cột</b><small>'+esc([...slots.csv,...slots.tpl].map(f=>f.name).join(", "))+'</small></div><span class="st">✓</span></div>':"");
    $("importSubmit").disabled=!(slots.ct.length||slots.csv.length||slots.tpl.length);
  }
  async function addFiles(list){
    for(const f of list){
      if(!/\.(xlsx|xlsm|csv)$/i.test(f.name)){logLine('Bỏ qua "'+f.name+'": chỉ đọc .xlsx / .xlsm / .csv.',true);continue;}
      try{
        if(/\.csv$/i.test(f.name)){slots.csv.push(f);logLine("Tệp theo mẫu 9 cột: "+f.name);}
        else{
          const book=await openBook(f),kind=classify(book);
          if(kind==="ct"){
            if(slots.ct.some(x=>x.name===f.name&&x.size===f.size)){logLine('"'+f.name+'" đã nạp rồi — bỏ qua.');continue;}
            slots.ct.push({name:f.name,path:f.webkitRelativePath||f.name,size:f.size,book});
            logLine("Đã nhận dữ liệu tồn kho #"+slots.ct.length+" (nhiều file cùng kỳ tự gộp): "+f.name+" · "+book.sheets.length+" sheet · "+sz(f.size));
          }else if(kind==="pt"){slots.pt={f,name:f.name,size:f.size,book};logLine("Đã nhận Thông tin phụ trợ: "+f.name);}
          else if(kind==="ng"){const ng=parseNG(book);slots.ng={f,name:f.name,size:f.size,ng};logLine("Đã nhận Ngành hàng: "+f.name+" · "+count.format(ng.rows)+" mã");}
          else if(kind==="prev")logLine('"'+f.name+'" là file tổng hợp kỳ trước — dashboard so sánh trực tiếp giữa các ngày đã nhập, bỏ qua.');
          else{slots.tpl.push(f);logLine('"'+f.name+'": không nhận diện được loại SAP — coi như tệp theo mẫu 9 cột.');}
        }
      }catch(e){logLine('Lỗi đọc "'+f.name+'": '+e.message,true);}
      slotRender();
    }
  }
  async function submitSAP(){
    logLine("Đọc "+slots.ct.length+" file dữ liệu tồn kho…");await tick();
    let CT=null;
    for(const b of slots.ct){
      const C1=parseCT(b.book);
      if(!CT)CT=C1;else{CT.recs=CT.recs.concat(C1.recs);Object.assign(CT.summary,C1.summary);}
      logLine("  · "+b.name+": "+count.format(C1.recs.length)+" dòng");
    }
    let PT={plants:{},warns:[]};
    if(slots.pt){logLine("Đọc Thông tin phụ trợ: "+slots.pt.name);PT=parsePT(slots.pt.book);logLine("  · "+Object.keys(PT.plants).length+" plant được map Tỉnh/Khu vực");}
    let NG=null;
    if(slots.ng){logLine("Đọc Ngành hàng: "+slots.ng.name);NG=slots.ng.ng;logLine("  · "+count.format(NG.rows)+" mã ngành hàng");}
    const o={date:$("importDate").value,mode:$("optMode").value,noDateOld:$("noDateOpt").value==="old"};
    const dh=slots.ct.reduce((m,b)=>{const e=dateFromPath({name:b.path});return e&&(!m||e.d.getTime()>m.d.getTime())?e:m;},null);
    const {d,note}=resolveDate(o,dh?dh.d:null,dh?dh.src:"",CT.recs);
    const iso=isoOf(d);
    if(snapshots.has(iso))throw Error("Ngày "+prettyDate(iso)+" đã có dữ liệu trong trang. Điền ngày chốt hoặc chọn kỳ khác.");
    logLine("Ngày chốt: "+prettyDate(iso)+" ("+note+")");
    const {rows,skipped}=rowsFromReps(CT.recs,PT.plants,CT.summary,d,o.noDateOld,NG?NG.map:null);
    for(const p in skipped)logLine("  ! Bỏ qua "+skipped[p]+" dòng không xác định plant \""+p+"\".",true);
    const nNT=rows.filter(r=>r.kind==="Kho nhà thầu");
    if(nNT.length)logLine("  · "+count.format(nNT.length)+" dòng kho nhà thầu · "+money(nNT.reduce((s,r)=>s+r.value,0))+" tỷ");
    if(!Number.isSafeInteger(sum(rows)))throw Error("Tổng giá trị vượt giới hạn tính toán.");
    if(rows.length>20000000)throw Error("Kỳ có hơn 20 triệu dòng — vượt giới hạn bộ nhớ của trình duyệt.");
    snapshots.set(iso,{demo:false,rows});
    await saveSnap(iso);
    return iso;
  }
  const SKIPDIR=/^(\.|\$|node_modules$|__MACOSX$|System Volume Information$|Windows$|Program Files)/i;
  async function walkDir(h,path,out,cap){
    for await(const e of h.values()){
      if(out.length>=cap)return out;
      if(e.kind==="directory"){if(!SKIPDIR.test(e.name))await walkDir(e,path+e.name+"/",out,cap);}
      else if(/\.(xlsx|xlsm)$/i.test(e.name)&&!/^~\$/.test(e.name)){try{const f=await e.getFile();Object.defineProperty(f,"webkitRelativePath",{value:path+e.name});out.push(f);}catch(er){}}
    }
    return out;
  }
  async function entryFiles(ent,path,out){
    if(ent.isFile){await new Promise(ok=>ent.file(f=>{if(/\.(xlsx|xlsm)$/i.test(f.name)&&!/^~\$/.test(f.name)){Object.defineProperty(f,"webkitRelativePath",{value:path+f.name});out.push(f);}ok();},ok));}
    else if(ent.isDirectory&&!SKIPDIR.test(ent.name)){
      const rd=ent.createReader();let all=[],got;
      do{got=await new Promise(ok=>rd.readEntries(ok,()=>ok([])));all=all.concat([...got]);}while(got.length);
      for(const e of all)await entryFiles(e,path+ent.name+"/",out);
    }
  }
  const tm=(x)=>x.d?x.d.getTime():x.f.lastModified;
  function pickFor(arr,c){
    if(!arr.length)return null;
    const t0=tm(c),same=arr.filter(x=>x.dir===c.dir),pool=same.length?same:arr;
    const before=pool.filter(x=>tm(x)<=t0+864e5).sort((a,b)=>tm(b)-tm(a));
    return before[0]||pool.slice().sort((a,b)=>Math.abs(tm(a)-t0)-Math.abs(tm(b)-t0))[0];
  }
  const clsCache={};
  let kys=[];
  async function scanFolderDash(list){
    const files=list.filter(f=>/\.(xlsx|xlsm)$/i.test(f.name)&&!/^~\$/.test(f.name));
    if(!files.length){logLine("Không có file .xlsx trong nơi đã chọn.",true);return;}
    logLine("Rà "+files.length+" file Excel (kể cả thư mục con)…");await tick();
    const items=[];let nSkip=0;
    for(const f of files){
      const sig=(f.webkitRelativePath||f.name)+"|"+f.size+"|"+f.lastModified;
      try{
        let kind=clsCache[sig];
        if(kind===undefined){kind=classify(await openBook(f))||"-";clsCache[sig]=kind;}
        if(kind==="-"||kind==="prev"){nSkip++;continue;}
        const dp=dateFromPath(f);
        items.push({f,kind,d:dp&&dp.d,src:dp&&dp.src,dir:(f.webkitRelativePath||"").split("/").slice(0,-1).join("/")});
      }catch(e){logLine("  ! lỗi đọc "+f.name+": "+e.message,true);}
    }
    const by=(k)=>items.filter(x=>x.kind===k),cts=by("ct"),pts=by("pt"),ngs=by("ng");
    if(!cts.length){logLine("Không thấy dữ liệu tồn kho của các tỉnh trong nơi đã chọn.",true);return;}
    if(!pts.length&&slots.pt)pts.push({f:slots.pt.f,kind:"pt",d:null,src:"đã nạp tay",dir:""});
    if(!ngs.length&&slots.ng)ngs.push({f:slots.ng.f,kind:"ng",d:null,src:"đã nạp tay",dir:""});
    cts.forEach(c=>{c.pt=pickFor(pts,c);c.ng=pickFor(ngs,c);c.mt=tm(c);});
    cts.sort((a,b)=>a.mt-b.mt);
    logLine("Tìm thấy "+cts.length+" kỳ báo cáo tồn kho"+(pts.length?" · "+pts.length+" file phụ trợ":" · không có file phụ trợ (dùng sheet Tổng hợp)")+(ngs.length?" · "+ngs.length+" file ngành hàng":"")+(nSkip?" · bỏ qua "+nSkip+" file không liên quan":"")+".","ok");
    renderKys(cts);
  }
  function renderKys(list){
    kys=list||[];
    const box=$("kysBox");
    if(!kys.length){box.innerHTML="";return;}
    box.innerHTML='<table class="kys"><thead><tr><th></th><th>Ngày kỳ</th><th>Nguồn ngày</th><th>File báo cáo tồn kho</th><th>Phụ trợ</th><th>Ngành hàng</th><th>Trạng thái</th></tr></thead><tbody>'+kys.map((c,i)=>{
      const iso=c.d?isoOf(c.d):"",dup=iso&&snapshots.has(iso);
      return '<tr><td><input type="checkbox" class="ky" data-i="'+i+'"'+(!dup?" checked":'')+'></td><td>'+(c.d?prettyDate(iso):"<i>đọc từ nội dung</i>")+'</td><td>'+esc(c.src||"nội dung file")+'</td><td>'+esc(c.f.webkitRelativePath||c.f.name)+' <small class="muted">'+sz(c.f.size)+'</small></td><td>'+(c.pt?esc(c.pt.f.name):"—")+'</td><td>'+(c.ng?esc(c.ng.f.name):"—")+'</td><td>'+(dup?'<span class="dup">đã có trong trang</span>':'<span class="nw">mới</span>')+'</td></tr>';
    }).join("")+'</tbody></table><div class="actions" style="margin-top:8px"><button type="button" class="primary" id="kysGo">Nhập các kỳ đã chọn</button><button type="button" id="kysAll">Chọn tất cả</button><span class="muted">Mỗi kỳ nhập xong thành một ngày chốt để so sánh.</span></div>';
    $("kysGo").addEventListener("click",async()=>{
      const sel=kys.filter((c,i)=>document.querySelectorAll(".ky")[i].checked);
      impDoneHide();$("impLog").replaceChildren();$("impLog").hidden=false;$("kysGo").disabled=true;
      try{await processKys(sel);}finally{$("kysGo").disabled=false;renderKys(kys);}
    });
    $("kysAll").addEventListener("click",()=>document.querySelectorAll(".ky").forEach(cb=>{cb.checked=true;}));
  }
  async function processKys(sel){
    if(!sel.length){logLine("Chưa chọn kỳ nào.",true);return;}
    sel=sel.slice().sort((a,b)=>a.mt-b.mt);
    const o={mode:$("optMode").value,noDateOld:$("noDateOpt").value==="old"};
    let nNew=0;
    for(const c of sel){
      try{
        logLine("━━ Kỳ: "+(c.f.webkitRelativePath||c.f.name));await tick();
        const book=await openBook(c.f),CT=parseCT(book);
        let PT={plants:{},warns:[]};
        if(c.pt)PT=parsePT(await openBook(c.pt.f));
        let NG=null;
        if(c.ng){NG=parseNG(await openBook(c.ng.f));logLine("  · Ngành hàng: "+c.ng.f.name+" ("+count.format(NG.rows)+" mã)");}
        const {d,note}=resolveDate({date:"",mode:o.mode},c.d,c.src,CT.recs);
        const iso=isoOf(d);
        if(snapshots.has(iso)){logLine("  ! Ngày "+prettyDate(iso)+" đã có trong trang — bỏ qua.",true);continue;}
        const {rows,skipped}=rowsFromReps(CT.recs,PT.plants,CT.summary,d,o.noDateOld,NG?NG.map:null);
        for(const p in skipped)logLine("  ! Bỏ qua "+skipped[p]+" dòng plant \""+p+"\".",true);
        const nNT=rows.filter(r=>r.kind==="Kho nhà thầu");
        if(nNT.length)logLine("  · "+count.format(nNT.length)+" dòng kho nhà thầu · "+money(nNT.reduce((s,r)=>s+r.value,0))+" tỷ");
        if(!Number.isSafeInteger(sum(rows)))throw Error("Tổng giá trị vượt giới hạn tính toán.");
        if(rows.length>20000000)throw Error("Kỳ có hơn 20 triệu dòng — vượt giới hạn bộ nhớ của trình duyệt.");
        snapshots.set(iso,{demo:false,rows});
        await saveSnap(iso);
        logLine("  ✓ "+prettyDate(iso)+": "+count.format(rows.length)+" dòng ("+note+")","ok");nNew++;
      }catch(e){logLine("  LỖI kỳ này: "+e.message,true);}
      await tick();
    }
    let newest="";
    if(nNew){newest=sel.map(c=>c.d?isoOf(c.d):"").filter(k=>k&&snapshots.has(k)&&!snapshots.get(k).demo).sort().reverse()[0];resetFilters();setDates(newest||$("period").value,"");render();}
    if(nNew&&newest&&snapshots.has(newest))impDoneShow("Đã nhập <b>"+nNew+"/"+sel.length+" kỳ</b> — kỳ mới nhất <b>"+prettyDate(newest)+"</b> · "+count.format(snapshots.get(newest).rows.length)+" dòng · <b>"+money(sum(snapshots.get(newest).rows))+" tỷ</b>.");
    logLine("Hoàn tất: nhập mới "+nNew+"/"+sel.length+" kỳ.","ok");
  }
  async function onSubmit(event){
    event.preventDefault();
    const submit=$("importSubmit"),status=$("error");
    status.textContent="";
    submit.disabled=true;
    impDoneHide();$("impLog").replaceChildren();$("impLog").hidden=true;
    submit.textContent="Đang nhập dữ liệu…";
    try{
      if(slots.ct.length){
        const iso=await submitSAP();
        resetFilters();setDates(iso,"");render();
        const s=snapshots.get(iso);
        logLine("✓ Đã nhập kỳ "+prettyDate(iso)+" — "+count.format(s.rows.length)+" dòng.","ok");
        impDoneShow("Kỳ chốt <b>"+prettyDate(iso)+"</b> · "+count.format(s.rows.length)+" dòng · <b>"+money(sum(s.rows))+" tỷ</b> đã nạp vào dashboard.");
      }else if(slots.csv.length||slots.tpl.length){
        const date=$("importDate").value;
        if(!date)throw Error("Tệp theo mẫu cần ngày chốt: điền \"Ngày chốt\" hoặc nạp file SAP để tự suy ngày.");
        if(snapshots.has(date))throw Error("Ngày này đã có dữ liệu. Chọn ngày chốt khác.");
        const warehouses=new Map();let rows=[];
        for(const f of[...slots.csv,...slots.tpl]){
          logLine("Đang đọc tệp: "+f.name);
          let parsed;
          try{
            if(/\.csv$/i.test(f.name))parsed={rows:parseCsv(await f.text())};
            else{const b=await parseXlsx(f);parsed={rows:b.sheets[0].rows,date1904:b.date1904};}
            rows=rows.concat(validateImport(parsed.rows,date,parsed.date1904||false,warehouses));
          }catch(error){
            throw Error("Tệp "+f.name+" · "+(error instanceof RangeError?"Không đọc được cấu trúc tệp. Hãy lưu lại dưới dạng .xlsx hoặc CSV.":error.message));
          }
        }
        if(!Number.isSafeInteger(sum(rows)))throw Error("Tổng giá trị vượt giới hạn tính toán.");
        snapshots.set(date,{demo:false,rows});
        await saveSnap(date);
        resetFilters();setDates(date,"");render();
        impDoneShow("Kỳ chốt <b>"+prettyDate(date)+"</b> · "+count.format(rows.length)+" dòng · <b>"+money(sum(rows))+" tỷ</b> đã nạp vào dashboard.");
      }else throw Error("Chưa có tệp nào. Bấm \"Chọn thư mục\" hoặc \"Chọn tệp\", hoặc kéo thả file vào đây.");
    }catch(error){logLine(error.message,true);status.textContent=error.message;}
    finally{submit.disabled=false;submit.textContent="Nhập dữ liệu";slotRender();}
  }
  $("impDoneGo").addEventListener("click",()=>{
    impDoneHide();
    $("importDialog").close();$("importForm").reset();clearSlots();
  });
  function renderSnaps(){
    const box=$("snapList");if(!box)return;
    const items=[...snapshots.keys()].sort().reverse();
    box.replaceChildren(...items.map(d=>{
      const s=snapshots.get(d);
      const row=document.createElement("div");row.className="snaprow";
      const t=span(prettyDate(d)+" · "+(s.demo?"Dữ liệu mô phỏng":"Dữ liệu đã nhập")+" · "+count.format(s.rows.length)+" dòng");
      t.title=t.textContent;
      const b=document.createElement("button");b.type="button";b.textContent="Xóa";
      b.addEventListener("click",()=>{
        if(snapshots.size<=1){logLine("Không xóa được kỳ cuối cùng. Nhập kỳ mới trước khi xóa kỳ này.",true);return;}
        snapshots.delete(d);idbDel(d);
        const keys=[...snapshots.keys()].sort();
        if(!snapshots.has($("period").value))$("period").value=keys[keys.length-1]||"";
        if(!snapshots.has($("compare").value))$("compare").value="";
        setDates($("period").value,$("compare").value);
        page=0;render();renderSnaps();
        logLine("Đã xóa kỳ "+prettyDate(d)+" — còn "+snapshots.size+" kỳ trong phiên.","ok");
      });
      row.append(t,b);
      return row;
    }));
    if(!items.length){const e=span("Chưa có dữ liệu nào trong phiên.");e.className="muted";box.append(e);}
  }
  function idbOpen(){return new Promise((res,rej)=>{let done=false;const q=indexedDB.open("dash_vtn",2);const to=setTimeout(()=>{if(!done){done=true;rej(Error("IndexedDB không phản hồi"));}},5000);q.onupgradeneeded=()=>{const db=q.result;if(!db.objectStoreNames.contains("kv"))db.createObjectStore("kv");if(!db.objectStoreNames.contains("kys"))db.createObjectStore("kys");};q.onsuccess=()=>{if(!done){done=true;clearTimeout(to);res(q.result);}};q.onerror=()=>{if(!done){done=true;clearTimeout(to);rej(q.error);}};});}
  async function idbSet(k,v){const db=await idbOpen();return new Promise((res,rej)=>{const tx=db.transaction("kv","readwrite");tx.objectStore("kv").put(v,k);tx.oncomplete=()=>res();tx.onerror=()=>rej(tx.error);});}
  async function idbGet(k){const db=await idbOpen();return new Promise((res,rej)=>{const tx=db.transaction("kv","readonly");const r=tx.objectStore("kv").get(k);r.onsuccess=()=>res(r.result);r.onerror=()=>rej(r.error);});}
  function pickNewest(list){
    let best=-1;const dm=new Map();
    for(const f of list){const dp=dateFromPath(f);const t=dp&&dp.d?dp.d.getTime():null;dm.set(f,t);if(t!=null&&t>best)best=t;}
    return list.filter(f=>{const t=dm.get(f);return t==null||t===best;});
  }
  async function syncDir(h){
    try{
      const list=await walkDir(h,h.name+"/",[],5000);
      const pick=pickNewest(list);
      if(!pick.length)return;
      logLine("⟳ Tự động rà thư mục \""+h.name+"\" — lấy "+pick.length+" file kỳ mới nhất…");await tick();
      await scanFolderDash(pick);
      const before=new Set(snapshots.keys());
      const sel=kys.filter(c=>!c.d||!snapshots.has(isoOf(c.d)));
      if(!sel.length){logLine("⟳ Số liệu trong trang đã là mới nhất.","ok");return;}
      await processKys(sel);
      const fresh=[...snapshots.keys()].filter(k=>!before.has(k)).sort();
      resetFilters();
      setDates(fresh.length?fresh[fresh.length-1]:$("period").value,"");
      render();
      logLine("⟳ Đã tự cập nhật số liệu mới nhất: kỳ "+prettyDate($("period").value)+".","ok");
    }catch(e){logLine("Tự động cập nhật lỗi: "+(e&&e.message||e),true);}
  }
  async function autoSync(){
    try{
      const h=await idbGet("dir");
      if(!h)return;
      const p=await h.queryPermission({mode:"read"});
      if(p==="granted"){await syncDir(h);return;}
      const once=async()=>{try{if(await h.requestPermission({mode:"read"})==="granted")await syncDir(h);}catch(e){}};
      window.addEventListener("pointerdown",once,{once:true});
    }catch(e){}
  }
  const idbReq=(r)=>new Promise((res,rej)=>{r.onsuccess=()=>res(r.result);r.onerror=()=>rej(r.error);});
  const txDone=(tx)=>new Promise((res,rej)=>{tx.oncomplete=()=>res();tx.onerror=()=>rej(tx.error);tx.onabort=()=>rej(tx.error||Error("IndexedDB abort"));});
  async function idbDel(k){try{const db=await idbOpen();const tx=db.transaction("kys","readwrite");tx.objectStore("kys").delete(k);await txDone(tx);db.close();}catch(e){}}
  function gzipBlob(text){return new Response(new Blob([text]).stream().pipeThrough(new CompressionStream("gzip"))).blob();}
  async function gunzipText(blob){return await new Response(blob.stream().pipeThrough(new DecompressionStream("gzip"))).text();}
  async function saveSnap(iso){
    try{
      const snap=snapshots.get(iso);if(!snap||snap.demo)return;
      const wh=[],wi=new Map(),cd=[],ci=new Map(),tn=[],ng=[],rw=[];
      for(const r of snap.rows){
        const wk=r.id+"|"+r.kind;
        let w=wi.get(wk);if(w===undefined){w=wh.length;wi.set(wk,w);wh.push([r.id,r.name,r.kind,r.region]);}
        let c=ci.get(r.code);if(c===undefined){c=cd.length;ci.set(r.code,c);cd.push(r.code);tn.push(r.item||"");ng.push(r.nganh||"");}
        rw.push(w+","+c+","+r.age+","+(r.quantity||0)+","+r.value);
      }
      const blob=await gzipBlob('{"v":1,"wh":'+JSON.stringify(wh)+',"cd":'+JSON.stringify(cd)+',"tn":'+JSON.stringify(tn)+',"ng":'+JSON.stringify(ng)+',"rw":['+rw.join(",")+']}');
      const db=await idbOpen();const tx=db.transaction("kys","readwrite");tx.objectStore("kys").put({blob,n:snap.rows.length,t:Date.now()},iso);await txDone(tx);db.close();
    }catch(e){}
  }
  function reviveSnap(rec){
    const {wh,cd,tn,ng,rw}=rec,out=new Array(rw.length/5);
    for(let i=0;i<rw.length;i+=5){
      const w=wh[rw[i]],c=rw[i+1];
      out[i/5]={id:w[0],name:w[1],kind:w[2],region:w[3],code:cd[c],item:tn[c],nganh:ng[c],age:rw[i+2],quantity:rw[i+3],value:rw[i+4]};
    }
    return out;
  }
  async function loadSaved(tries){
    let n=0;
    try{
      try{navigator.storage.persist&&navigator.storage.persist();}catch(e){}
      const db=await idbOpen(),st=db.transaction("kys","readonly").objectStore("kys");
      const ks=await idbReq(st.getAllKeys()),vs=await idbReq(st.getAll());db.close();
      for(let i=0;i<ks.length;i++){
        try{
          const iso=String(ks[i]);if(!/^\d{4}-\d{2}-\d{2}$/.test(iso))continue;
          const rec=JSON.parse(await gunzipText(vs[i].blob));
          if(!rec||rec.v!==1||!Array.isArray(rec.rw))continue;
          snapshots.set(iso,{demo:false,rows:reviveSnap(rec)});n++;
        }catch(e){}
      }
    }catch(e){}
    if(n){
      const real=[...snapshots.keys()].filter(k=>!snapshots.get(k).demo).sort().reverse();
      resetFilters();setDates(real[0],"");page=0;render();renderSnaps();
      logLine("⟳ Đã khôi phục "+n+" kỳ đã nhập từ lần mở trước — đang hiện kỳ "+prettyDate(real[0])+".","ok");
    }else if((tries||0)<3)setTimeout(()=>loadSaved((tries||0)+1),(tries||0)+2*1000);
  }
  function wire(){
    $("openImport").addEventListener("click",()=>{$("error").textContent="";$("error").classList.remove("info");$("importDialog").showModal();slotRender();renderSnaps();});
    $("closeImport").addEventListener("click",()=>$("importDialog").close());
    $("template").addEventListener("click",()=>download("mau_ton_kho.csv",[columns,
      ["V011","Hòa Lạc","Tổng kho","Khu vực 1","VT-00001","Cáp quang ADSS","2022-08-15",120,360000000],
      ["V011","Hòa Lạc","Tổng kho","Khu vực 1","VT-00002","Tủ nguồn AC","2026-01-20",65,520000000]
    ]));
    $("pickFiles").addEventListener("click",()=>$("file").click());
    $("file").addEventListener("change",()=>{const a=[...$("file").files];$("file").value="";addFiles(a);});
    $("dirBtn").addEventListener("click",async()=>{
      if(window.showDirectoryPicker){
        try{const h=await window.showDirectoryPicker({mode:"read"});try{await idbSet("dir",h);}catch(e){}const list=await walkDir(h,h.name+"/",[],5000);await scanFolderDash(list);}
        catch(e){if(!e||e.name!=="AbortError")logLine("Không mở được thư mục: "+e.message,true);}
      }else $("dirin").click();
    });
    $("dirin").addEventListener("change",()=>{const a=[...$("dirin").files];$("dirin").value="";scanFolderDash(a);});
    const dlg=$("importDialog"),dz=$("dz");
    ["dragenter","dragover"].forEach(e=>dlg.addEventListener(e,ev=>{ev.preventDefault();dlg.classList.add("dzon");dz.classList.add("on");}));
    ["dragleave","drop"].forEach(e=>dlg.addEventListener(e,ev=>{ev.preventDefault();dlg.classList.remove("dzon");dz.classList.remove("on");}));
    dz.addEventListener("click",()=>$("file").click());
    dz.addEventListener("keydown",ev=>{if(ev.key==="Enter"||ev.key===" "){ev.preventDefault();$("file").click();}});
    dlg.addEventListener("drop",async ev=>{
      const its=ev.dataTransfer.items,ents=[],fl=ev.dataTransfer.files?[...ev.dataTransfer.files]:[];
      if(its&&its.length)for(const it of its){const en=it.webkitGetAsEntry&&it.webkitGetAsEntry();if(en)ents.push(en);}
      if(ents.some(e=>e.isDirectory)){const out=[];for(const en of ents)await entryFiles(en,"",out);await scanFolderDash(out);}
      else if(fl.length)await addFiles(fl);
    });
    $("importForm").addEventListener("submit",onSubmit);
    slotRender();
  }
  return {slots,addFiles,clearSlots,slotRender,submitSAP,scanFolderDash,processKys,renderKys,wire,classify,parseCT,parsePT,parseNG,guessDate,dateFromPath,dateFromText,rowsFromReps,resolveDate,pickNewest,syncDir,autoSync,saveSnap,loadSaved,idbDel};
})();
setOptions($("age"),[["","Mọi nhóm tuổi tồn"],...ages.map((x,i)=>[String(i),x])]);
setOptions($("ageNganh"),[["","Mọi nhóm tuổi tồn"],...ages.map((x,i)=>[String(i),x])]);
setDates(dates[1],dates[0]);
$("period").addEventListener("change",()=>{setDates($("period").value,$("compare").value);page=0;render();});
for(const id of ["compare","kind","region","warehouse","age","ageNganh"]) {
  $(id).addEventListener("change",()=>{page=0;render();});
}
$("prov").addEventListener("change",()=>{$("warehouse").value="";page=0;render();});
$("query").addEventListener("input",()=>{page=0;render();});
$("prev").addEventListener("click",()=>{if(page>0){page--;render();}});
$("next").addEventListener("click",()=>{page++;render();});
$("reset").addEventListener("click",()=>{resetFilters();render();});
$("oldToggle").addEventListener("click",()=>{$("age").value=$("age").value==="5"?"":"5";page=0;render();$("detailBox").scrollIntoView({behavior:"smooth",block:"start"});});
$("ntToggle").addEventListener("click",()=>{$("kind").value=$("kind").value==="Kho nhà thầu"?"":"Kho nhà thầu";page=0;render();});
$("export").addEventListener("click",()=>{
  download("ton_kho_chi_tiet_"+$("period").value+".csv",[
    ["Mã vật tư","Tên vật tư","Ngành hàng","Kho","Tuổi tồn","Số lượng","Giá trị (VND)"],
    ...visible.map(r=>[r.code||"",r.item||"",r.nganh||"",(r.name+" · "+r.id).toUpperCase(),ages[r.age],r.quantity||0,r.value])
  ]);
});
const CFG=(function(){
  const LK="dash_vtn/cfg",SK="dash_vtn/cfgkey";
  const DEF={baseUrl:"https://api.netmind.ai/inference-api/openai/v1",model:"",org:{capTren:"TỔNG CÔNG TY MANG LƯỚI VIETTEL",donVi:"Phòng Đầu tư & Quản lý tài sản (ĐT&QLTS)",diaDiem:"Hà Nội",chucDanh:"Chuyên viên",soHieu:"VTNet-ĐT&QLTS",hanTra:10},thr:{d90y:25,d90r:40,d365y:10,d365r:20},noTender:false};
  let mem=null;
  function load(){if(mem)return mem;try{mem=Object.assign({},DEF,JSON.parse(localStorage.getItem(LK)||"{}"));}catch(e){mem=Object.assign({},DEF);}mem.org=Object.assign({},DEF.org,mem.org||{});mem.thr=Object.assign({},DEF.thr,mem.thr||{});return mem;}
  function save(){try{localStorage.setItem(LK,JSON.stringify(load()));}catch(e){}}
  function getKey(){try{return localStorage.getItem(SK)||sessionStorage.getItem(SK)||"";}catch(e){return "";}}
  function setKey(k,remember){try{localStorage.removeItem(SK);sessionStorage.removeItem(SK);if(k)(remember?localStorage:sessionStorage).setItem(SK,k);}catch(e){}}
  function ready(){const c=load();return !!getKey()&&!!c.baseUrl&&!!c.model;}
  async function api(path,opts){const c=load(),key=getKey();if(!key)throw Error("Chưa cấu hình API key (⚙ Cài đặt)");const u=c.baseUrl.replace(/\/+$/,"")+path;const r=await fetch(u,Object.assign({headers:Object.assign({Authorization:"Bearer "+key},(opts&&opts.headers)||{})},opts||{}));if(!r.ok){let m="HTTP "+r.status;try{const j=await r.json();m=(j.error&&j.error.message)||m;}catch(e){}throw Error(m);}return r.json();}
  async function fetchModels(){const j=await api("/models");const ids=(j.data||[]).map(m=>m.id).filter(Boolean);$("cfgModels").replaceChildren(...ids.map(i=>{const o=document.createElement("option");o.value=i;return o;}));return ids;}
  async function chat(q,sys){const c=load();const j=await api("/chat/completions",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({model:c.model,temperature:0.2,messages:[{role:"system",content:sys},{role:"user",content:q}]})});const t=j.choices&&j.choices[0]&&j.choices[0].message&&j.choices[0].message.content;return String(t||"").trim();}
  return {load,save,getKey,setKey,ready,fetchModels,chat};
})();
const AI=(function(){
  const esc=(s)=>String(s??"").replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;");
  const QS=[
    "Đến ngày chốt gần nhất, tổng giá trị tồn của 03 tổng kho và 34 kho tỉnh là bao nhiêu? Tăng hay giảm bao nhiêu so với cuối tháng trước?",
    "Kho nào có giá trị tồn tăng nhiều nhất trong tháng? Những mã vật tư và giao dịch nhập, xuất, điều chuyển nào tạo ra phần lớn mức tăng?",
    "Xếp hạng 10 kho có giá trị tồn từ 3 năm trở lên cao nhất. Cho biết giá trị, tỷ trọng trên tổng tồn của từng kho và 5 mã vật tư có giá trị tồn lâu lớn nhất tại mỗi kho.",
    "Trong 90 ngày tới, những lô nào sẽ chạm ngưỡng 3 năm nếu vẫn còn tồn? Liệt kê kho, mã vật tư, số lượng và giá trị.",
    "Có đề nghị mua hoặc cấp mới nào trùng với mã vật tư đang khả dụng tại kho khác? Kho nào có thể điều chuyển, đáp ứng được bao nhiêu và còn thiếu bao nhiêu?",
    "Những mã vật tư nào đã 12 tháng chưa xuất sử dụng? Mã nào đã có nhu cầu sử dụng, mã nào đang chờ xác nhận phương án xử lý?",
    "Phương án xử lý tồn kho nào đã được duyệt nhưng chưa hoàn thành? Vướng ở bước nào, đơn vị nào phụ trách và đã quá hạn bao nhiêu ngày?",
    "Tháng này từng đơn vị đã xử lý được bao nhiêu giá trị tồn từ 3 năm trở lên so với chỉ tiêu được giao? Đơn vị nào chưa đạt và còn thiếu bao nhiêu?",
    "Kho nào có chênh lệch giữa số dư hệ thống và kết quả kiểm kê? Chênh lệch ở mã nào, số lượng và giá trị bao nhiêu, ai đang xử lý?"
  ];
  const curIso=()=>$("period").value;
  const cur=()=>snapshots.get(curIso());
  function prevSnap(){
    const c=$("compare").value;
    if(c&&c!==curIso()&&snapshots.has(c)&&snapshots.get(c).demo===cur().demo)return{iso:c,s:snapshots.get(c),tag:"kỳ được chọn so sánh"};
    const all=[...snapshots.keys()].sort().filter(k=>k!==curIso()&&snapshots.get(k).demo===cur().demo);
    for(let i=all.length-1;i>=0;i--){if(all[i]<curIso())return{iso:all[i],s:snapshots.get(all[i]),tag:"kỳ trước liền kề"};}
    return null;
  }
  function scoped(s){
    const kindV=$("kind").value,regionV=$("region").value,whV=$("warehouse").value,provV=$("prov").value;
    const selCode=provV?vnCodeOf(provV):"";
    const out=[];
    for(const r of s.rows){
      if(kindV&&r.kind!==kindV)continue;
      if(regionV&&r.region!==regionV)continue;
      if(whV&&r.id!==whV)continue;
      if(provV&&(r._pc||(r._pc=vnCodeOf(r.name)))!==selCode)continue;
      out.push(r);
    }
    return out;
  }
  const sumv=(rows)=>rows.reduce((a,r)=>a+r.value,0);
  function scopeTag(){
    const f=[["kind","Loại kho"],["region","Khu vực"],["warehouse","Kho"],["prov","Tỉnh"]].map(([id,l])=>$(id).value?l+" «"+$(id).value+"»":null).filter(Boolean);
    return f.length?"lọc "+f.join(", "):"tất cả kho";
  }
  const head=()=>" <p><b>Kỳ chốt "+prettyDate(curIso())+"</b>"+(cur().demo?' <span class="badge">Dữ liệu mô phỏng</span>':"")+" · "+esc(scopeTag())+"</p>";
  const table=(cols,rowsH)=>'<div class="scroll"><table><thead><tr>'+cols.map(c=>'<th'+(c[1]?' class="num"':'')+'>'+esc(c[0])+"</th>").join("")+'</tr></thead><tbody>'+(rowsH||"")+"</tbody></table></div>";
  const na=(msg,need)=>head()+"<p>"+msg+"</p>"+(need?'<p class="ai-note">Để trả lời được câu này, bổ sung thêm dữ liệu: '+need+"</p>":"");
  const AGG=[
    ()=>{
      const rows=scoped(cur()),total=sumv(rows);
      const byK=new Map();
      for(const r of rows){const g=byK.get(r.kind)||{q:0,v:0,n:new Set()};g.q+=r.quantity||0;g.v+=r.value;g.n.add(r.id);byK.set(r.kind,g);}
      const kinds=[...byK.entries()].sort((a,b)=>b[1].v-a[1].v).map(([k,g])=>"<tr><td>"+esc(k)+"</td><td>"+g.n.size+"</td>"+'<td class="num">'+count.format(g.q)+'</td><td class="num">'+money(g.v)+'</td><td class="num">'+(total?amount.format(g.v/total*100):"0")+"%</td></tr>").join("");
      let dHtml;
      const p=prevSnap();
      if(p){const pt=sumv(scoped(p.s)),d=total-pt;
        dHtml='<p class="ai-note">So với '+prettyDate(p.iso)+" ("+esc(p.tag)+'): <b class="'+(d>0?"up":d<0?"down":"")+'">'+(d>0?"+":"")+money(d)+" tỷ</b> ("+(pt?amount.format(Math.abs(d)/pt*100):"0")+"% "+(d>=0?"tăng":"giảm")+")</p>";}
      else dHtml='<p class="ai-note">Chưa có kỳ nào khác để so sánh.</p>';
      return head()+"<p>Tổng giá trị tồn: <span class=\"big\">"+money(total)+" tỷ</span></p>"+dHtml+table([["Loại kho"],["Số kho"],["Số lượng",1],["Giá trị (tỷ)",1],["Tỷ trọng",1]],kinds)+'<p class="ai-note">Hỏi đúng phạm vi «03 tổng kho và 34 kho tỉnh» thì bỏ lọc (bấm «Đặt lại bộ lọc»); câu trả lời luôn tính trên bộ lọc đang hiển thị.</p>';
    },
    ()=>{
      const p=prevSnap();
      if(!p)return na("Chưa có kỳ nào khác trong trang nên chưa so được mức tăng.","một kỳ tồn kho trước đó (file kỳ cũ cùng dạng).");
      const agg=(s)=>{const m=new Map();for(const r of s.rows){const g=m.get(r.id)||{name:r.name,v:0};g.v+=r.value;m.set(r.id,g);}return m;};
      const A=agg(cur()),B=agg(p.s);
      const d=[...A].map(([id,g])=>({id,name:g.name,v:g.v-(B.get(id)?B.get(id).v:0)})).sort((a,b)=>b.v-a.v);
      const top=d[0];
      if(!top||top.v<=0)return head()+"<p>Không có kho nào tăng giá trị tồn so với "+prettyDate(p.iso)+".</p>";
      const byCode=(s,id)=>{const m=new Map();for(const r of s.rows){if(r.id!==id)continue;const g=m.get(r.code)||{item:r.item,q:0,v:0};g.q+=r.quantity||0;g.v+=r.value;m.set(r.code,g);}return m;};
      const CA=byCode(cur(),top.id),CB=byCode(p.s,top.id);
      const items=[...CA].map(([c,g])=>({c,item:g.item,q:g.q,d:g.v-(CB.get(c)?CB.get(c).v:0)})).sort((a,b)=>b.d-a.d).slice(0,5);
      const rows=d.slice(0,5).map((x,i)=>"<tr><td>"+(i+1)+"</td><td>"+esc(x.name)+" · "+esc(x.id)+'</td><td class="num">'+(x.v>0?"+":"")+money(x.v)+"</td></tr>").join("");
      const irows=items.filter(x=>x.d>0).map(x=>"<tr><td>"+esc(x.c)+"</td><td>"+esc(x.item||"")+'</td><td class="num">'+count.format(x.q)+'</td><td class="num">+'+money(x.d)+"</td></tr>").join("");
      return head()+"<p>So với "+prettyDate(p.iso)+" — kho tăng nhiều nhất: <b>"+esc(top.name)+" · "+esc(top.id)+'</b> — <span class="big">+'+money(top.v)+" tỷ</span></p>"+table([["#"],["Kho"],["Tăng (tỷ)",1]],rows)+"<h3>5 mã tăng mạnh nhất tại kho này</h3>"+table([["Mã vật tư"],["Tên vật tư"],["Số lượng",1],["Tăng (tỷ)",1]],irows)+'<p class="ai-note">Mức tăng tính từ số dư hai kỳ; dashboard không lưu từng giao dịch nhập/xuất/điều chuyển nên không tách được theo từng giao dịch.</p>';
    },
    ()=>{
      const rows=cur().rows,total=sumv(rows);
      const byK=new Map();
      for(const r of rows){if(r.age!==5)continue;let g=byK.get(r.id);if(!g){g={name:r.name,v:0,items:new Map()};byK.set(r.id,g);}g.v+=r.value;const it=g.items.get(r.code)||{item:r.item,q:0,v:0};it.q+=r.quantity||0;it.v+=r.value;g.items.set(r.code,it);}
      const top=[...byK.entries()].map(([id,g])=>({id,name:g.name,v:g.v,items:[...g.items.values()].sort((a,b)=>b.v-a.v).slice(0,5)})).sort((a,b)=>b.v-a.v).slice(0,10);
      if(!top.length)return head()+"<p>Không có tồn từ 3 năm trong kỳ này.</p>";
      const rowsH=top.map((x,i)=>"<tr><td>"+(i+1)+"</td><td>"+esc(x.name)+" · "+esc(x.id)+'</td><td class="num">'+money(x.v)+'</td><td class="num">'+(total?amount.format(x.v/total*100):"0")+"%</td><td>"+x.items.map(it=>esc((it.item||it.code||"").slice(0,60))+" ("+money(it.v)+")").join(" · ")+"</td></tr>").join("");
      const tOld=top.reduce((a,x)=>a+x.v,0);
      return head()+"<p>Tổng tồn từ 3 năm: <b>"+money(tOld)+" tỷ</b> ("+(total?amount.format(tOld/total*100):"0")+"% tổng tồn) · Top 10 kho:</p>"+table([["#"],["Kho"],["Giá trị (tỷ)",1],["% tổng tồn",1],["5 mã tồn lâu nhất"]],rowsH);
    },
    ()=>{
      const rows=cur().rows.filter(r=>r.age===4);
      if(!rows.length)return head()+"<p>Không có lô nào đang ở nhóm «2–dưới 3 năm».</p>";
      const byK=new Map();
      for(const r of rows){let g=byK.get(r.id);if(!g){g={name:r.name,q:0,v:0,n:0,items:new Map()};byK.set(r.id,g);}g.q+=r.quantity||0;g.v+=r.value;g.n++;const it=g.items.get(r.code)||{v:0};it.v+=r.value;g.items.set(r.code,it);}
      const top=[...byK.entries()].map(([id,g])=>({id,name:g.name,q:g.q,v:g.v,n:g.n,top:[...g.items.entries()].sort((a,b)=>b[1].v-a[1].v).slice(0,3)})).sort((a,b)=>b.v-a.v).slice(0,10);
      const rowsH=top.map((x,i)=>"<tr><td>"+(i+1)+"</td><td>"+esc(x.name)+" · "+esc(x.id)+'</td><td class="num">'+count.format(x.n)+'</td><td class="num">'+count.format(x.q)+'</td><td class="num">'+money(x.v)+"</td><td>"+x.top.map(([c,it])=>esc(c)+" ("+money(it.v)+")").join(" · ")+"</td></tr>").join("");
      return head()+"<p>Các lô đang «2–dưới 3 năm» — sẽ chạm ngưỡng 3 năm nếu vẫn còn tồn: <b>"+count.format(rows.length)+" dòng</b> · <b>"+money(sumv(rows))+" tỷ</b></p>"+table([["#"],["Kho"],["Số lô",1],["Số lượng",1],["Giá trị (tỷ)",1],["Mã giá trị cao nhất"]],rowsH)+'<p class="ai-note">Dữ liệu dashboard chỉ lưu nhóm tuổi (không lưu ngày nhập từng lô) nên đây là các lô chạm ngưỡng trong vòng tối đa ~12 tháng tới; để chốt đúng «90 ngày tới» cần dữ liệu ngày nhập chi tiết từng lô.</p>';
    },
    ()=>na("Chưa trả lời được từ dữ liệu hiện có: dashboard chỉ lưu số dư tồn theo kho/mã, không có danh mục <b>đề nghị mua / cấp mới</b> nên không so được mã trùng, cũng không tính được điều chuyển đáp ứng/thiếu.","file đề nghị mua/cấp mới (mã vật tư, số lượng đề nghị, ngày cần, đơn vị đề nghị) nạp cùng kỳ tồn kho."),
    ()=>na("Chưa trả lời được từ dữ liệu hiện có: từng dòng tồn kho chỉ có nhóm tuổi, <b>không lưu ngày xuất gần nhất</b> của mã nên không xác định được «12 tháng chưa xuất», nhu cầu sử dụng hay phương án chờ xác nhận.","cột «Ngày xuất cuối» theo mã vật tư (kèm trạng thái nhu cầu/phương án nếu có)."),
    ()=>na("Chưa trả lời được từ dữ liệu hiện có: dashboard không có dữ liệu <b>phương án xử lý</b> (bước đang vướng, đơn vị phụ trách, hạn hoàn thành, ngày duyệt).","file theo dõi phương án xử lý (số phương án, đơn vị, bước vướng, hạn, ngày duyệt)."),
    ()=>{
      let part="";
      const p=prevSnap();
      if(p){
        const oldBy=(s)=>{const m=new Map();for(const r of s.rows){if(r.age!==5)continue;const g=m.get(r.id)||{name:r.name,v:0};g.v+=r.value;m.set(r.id,g);}return m;};
        const A=oldBy(cur()),B=oldBy(p.s);
        const d=[...A].map(([id,g])=>({id,name:g.name,done:(B.get(id)?B.get(id).v:0)-g.v})).filter(x=>x.done>0).sort((a,b)=>b.done-a.done).slice(0,8);
        part=d.length?'<p class="ai-note">Tạm đo «đã xử lý» bằng mức <b>giảm</b> tồn từ 3 năm so với '+prettyDate(p.iso)+" (ước tính từ số dư):</p>"+table([["#"],["Đơn vị/kho"],["Giảm tồn 3 năm (tỷ)",1]],d.map((x,i)=>"<tr><td>"+(i+1)+"</td><td>"+esc(x.name)+" · "+esc(x.id)+'</td><td class="num">'+money(x.done)+"</td></tr>").join("")):'<p class="ai-note">Không có kho nào giảm tồn từ 3 năm so với '+prettyDate(p.iso)+".</p>";
      }
      return head()+"<p>Chưa có <b>chỉ tiêu xử lý tồn 3 năm</b> theo từng đơn vị nên chưa đối chiếu được đạt/chưa đạt.</p>"+part+'<p class="ai-note">Bổ sung file chỉ tiêu (đơn vị, chỉ tiêu giá trị) là sẽ tính được % hoàn thành và phần thiếu của từng đơn vị.</p>';
    },
    ()=>na("Chưa trả lời được từ dữ liệu hiện có: dashboard không có <b>kết quả kiểm kê</b> nên chưa đối chiếu được chênh lệch số dư hệ thống – kiểm kê.","file kết quả kiểm kê (mã vật tư, SL sổ sách, SL kiểm kê, giá trị, người phụ trách).")
  ];
  const fold=(v)=>String(v??"").normalize("NFD").replace(/[\u0300-\u036f]/g,"").replace(/đ/g,"d").replace(/\s+/g," ").trim().toLowerCase();
  const topCodes=(rows,n)=>{const m=new Map();for(const r of rows){const g=m.get(r.code)||{item:r.item,q:0,v:0};g.q+=r.quantity||0;g.v+=r.value;m.set(r.code,g);}return [...m.entries()].sort((a,b)=>b[1].v-a[1].v).slice(0,n);};
  const ntRow=(r)=>/^[VN]99[89]$/.test(r.id)||/nha thau/.test(fold(r.kind));
  function summary(pred,label){
    const rows=cur().rows.filter(pred);
    if(!rows.length)return "<p>Không có dữ liệu <b>"+esc(label)+"</b> trong kỳ "+prettyDate(curIso())+".</p>";
    const total=sumv(rows),nC=new Set(rows.map(r=>r.code)).size,nK=new Set(rows.map(r=>r.id)).size;
    const old=sumv(rows.filter(r=>r.age===5));
    const byK=new Map();for(const r of rows){const g=byK.get(r.id)||{name:r.name,v:0};g.v+=r.value;byK.set(r.id,g);}
    const krows=[...byK.entries()].sort((a,b)=>b[1].v-a[1].v).slice(0,5).map((x,i)=>"<tr><td>"+(i+1)+"</td><td>"+esc(x[1].name)+" · "+esc(x[0])+'</td><td class="num">'+money(x[1].v)+'</td><td class="num">'+(total?amount.format(x[1].v/total*100):"0")+"%</td></tr>").join("");
    const crows=topCodes(rows,5).map((x,i)=>"<tr><td>"+esc(x[0])+"</td><td>"+esc((x[1].item||"").slice(0,70))+'</td><td class="num">'+count.format(x[1].q)+'</td><td class="num">'+money(x[1].v)+"</td></tr>").join("");
    return "<p>Phạm vi <b>"+esc(label)+"</b>: <span class=\"big\">"+money(total)+" tỷ</span> · "+nK+" kho · "+count.format(nC)+" mã · tồn từ 3 năm: <b>"+money(old)+" tỷ</b> ("+(total?amount.format(old/total*100):"0")+"%)</p>"
      +(nK>1?table([["#"],["Kho"],["Giá trị (tỷ)",1],["% phạm vi",1]],krows):"")
      +"<h3>Top 5 mã theo giá trị</h3>"+table([["Mã vật tư"],["Tên vật tư"],["Số lượng",1],["Giá trị (tỷ)",1]],crows);
  }
  const KW=[
    [["tong","cuoi thang","03 tong kho","so voi"],0],
    [["tang","nhieu nhat","giao dich","dieu chuyen"],1],
    [["xep hang","10 kho","top 10","ty trong","ton lau","5 ma"],2],
    [["90 ngay","cham nguong","se cham","loi nao"],3],
    [["de nghi","cap moi","kha dung","con thieu"],4],
    [["12 thang","chua xuat","nhu cau"],5],
    [["duyet","hoan thanh","vuong","qua han"],6],
    [["chi tieu","don vi","chua dat"],7],
    [["kiem ke","chenh lech","so du he thong"],8]
  ];
  function riskAnswer(echo){
    const cfg=CFG.load();
    let rows=cur().rows;
    if(cfg.noTender)rows=rows.filter(r=>!/dau thau/.test(fold(r.item+" "+r.kind+" "+r.name)));
    const total=sumv(rows);
    if(!total)return echo+head()+"<p>Không có dữ liệu trong phạm vi lọc hiện tại.</p>";
    const o90=sumv(rows.filter(r=>r.age>=1)),o365=sumv(rows.filter(r=>r.age>=3));
    const byP=new Map();for(const r of rows){const g=byP.get(r.name)||{v:0,o:0};g.v+=r.value;if(r.age>=1)g.o+=r.value;byP.set(r.name,g);}
    const list=[...byP.entries()].map(([p,g])=>({p,v:g.v,o:g.o,r:g.v?g.o/g.v*100:0})).sort((a,b)=>b.r-a.r);
    const cls=(x)=>x>=cfg.thr.d90r?'<span class="pill old"><b>Cảnh báo đỏ</b></span>':x>=cfg.thr.d90y?'<span class="pill old">Cảnh báo vàng</span>':'<span class="pill">Trong ngưỡng</span>';
    const rowsH=list.slice(0,10).map((x,i)=>"<tr><td>"+(i+1)+"</td><td>"+esc(x.p)+'</td><td class="num">'+money(x.o)+'</td><td class="num">'+money(x.v)+'</td><td class="num">'+amount.format(x.r)+"%</td><td>"+cls(x.r)+"</td></tr>").join("");
    const warn=list.filter(x=>x.r>=cfg.thr.d90y);
    return echo+head()+"<p>Tổng tồn <span class=\"big\">"+money(total)+" tỷ</span>, trong đó <b>"+money(o90)+" tỷ ("+(total?amount.format(o90/total*100):"0")+"%)</b> trên 90 ngày"+(o365?" · <b>"+money(o365)+" tỷ</b> trên 365 ngày":"")+".</p>"
      +(warn.length?"<p>Có <b>"+warn.length+" tỉnh</b> vượt ngưỡng vàng "+cfg.thr.d90y+"% (tỷ lệ tồn >90 ngày / tổng tồn):</p>":"<p>Không tỉnh nào vượt ngưỡng vàng "+cfg.thr.d90y+"%.</p>")
      +table([["#"],["Tỉnh"],[">90 ngày (tỷ)",1],["Tổng (tỷ)",1],["Tỷ lệ >90 ngày",1],["Trạng thái"]],rowsH)
      +'<p class="ai-note">Ngưỡng đang dùng: >90 ngày vàng '+cfg.thr.d90y+"% / đỏ "+cfg.thr.d90r+"%; >365 ngày vàng "+cfg.thr.d365y+"% / đỏ "+cfg.thr.d365r+"% — chỉnh trong ⚙ Cài đặt. Câu trả lời tạo offline từ dữ liệu dashboard.</p>";
  }
  function logChat(q,box){
    try{const L=JSON.parse(localStorage.getItem("dash_vtn/aichat")||"[]");
      L.push({q:q,a:String(box.textContent||"").slice(0,400),ts:Date.now()});
      while(L.length>50)L.shift();
      localStorage.setItem("dash_vtn/aichat",JSON.stringify(L));
    }catch(e){}
  }
  function fallbackHtml(q){
    const rows=cur().rows;
    return '<p class="ai-note">Câu hỏi: «'+esc(q)+'»</p>'+head()+"<p>Chưa nhận diện được câu này. Trợ lý trả lời được theo số liệu dashboard:</p><ul><li>Tổng tồn & so sánh kỳ (câu mẫu 1)</li><li>Kho tăng nhiều nhất (câu 2)</li><li>Top 10 kho tồn 3 năm (câu 3)</li><li>Lô sắp chạm 3 năm (câu 4)</li><li>Gõ tên tỉnh (VD «Hà Nội») hoặc mã kho (VD «V610») để xem tổng hợp phạm vi đó</li><li>Nhà thầu · cơ cấu tuổi · ngành hàng · top mã vật tư · cảnh báo tồn lâu theo tỉnh</li></ul>"
      +'<p class="ai-note">Hiện tại: <b>'+money(sumv(rows))+" tỷ</b> · "+count.format(new Set(rows.map(r=>r.code)).size)+" mã · "+new Set(rows.map(r=>r.id)).size+" kho.</p>";
  }
  function routeFree(q){
    const s=fold(q);
    const echo='<p class="ai-note">Câu hỏi: «'+esc(q)+'»</p>';
    for(const o of $("prov").options){
      const v=o.value;
      if(v&&s.includes(fold(v)))return echo+head()+summary(r=>(r._pc||(r._pc=vnCodeOf(r.name)))===vnCodeOf(v),v);
    }
    for(const o of $("warehouse").options){
      const v=o.value;
      if(v&&s.toLowerCase().includes(String(v).toLowerCase()))return echo+head()+summary(r=>r.id===v,v);
    }
    if(s.includes("lau nhat")||s.includes("ton lau")||s.includes("qua 90")||s.includes("tren 90")||s.includes("canh bao")||s.includes("rui ro")||((s.includes("90 ngay")||s.includes("365 ngay"))&&s.includes("tinh")))return riskAnswer(echo);
    if(s.includes("nha thau"))return echo+head()+summary(ntRow,"kho nhà thầu");
    if(s.includes("tuoi")||s.includes("co cau tuoi")||s.includes("gio tre")){
      const rows=cur().rows,total=sumv(rows);
      const m=new Map();for(const r of rows){const g=m.get(r.age)||{q:0,v:0};g.q+=r.quantity||0;g.v+=r.value;m.set(r.age,g);}
      const rowsH=[...m.entries()].sort((a,b)=>a[0]-b[0]).map(([a,g])=>"<tr><td>"+esc(ages[a]||("Nhóm "+a))+'</td><td class="num">'+count.format(g.q)+'</td><td class="num">'+money(g.v)+'</td><td class="num">'+(total?amount.format(g.v/total*100):"0")+"%</td></tr>").join("");
      return echo+head()+table([["Nhóm tuổi"],["Số lượng",1],["Giá trị (tỷ)",1],["Tỷ trọng",1]],rowsH);
    }
    if(s.includes("nganh")){
      const rows=cur().rows,total=sumv(rows);
      const m=new Map();for(const r of rows){const g=m.get(r.nganh||"(khác)")||{q:0,v:0};g.q+=r.quantity||0;g.v+=r.value;m.set(r.nganh||"(khác)",g);}
      const rowsH=[...m.entries()].sort((a,b)=>b[1].v-a[1].v).slice(0,10).map((x,i)=>"<tr><td>"+(i+1)+"</td><td>"+esc(x[0])+'</td><td class="num">'+count.format(x[1].q)+'</td><td class="num">'+money(x[1].v)+'</td><td class="num">'+(total?amount.format(x[1].v/total*100):"0")+"%</td></tr>").join("");
      return echo+head()+table([["#"],["Ngành hàng"],["Số lượng",1],["Giá trị (tỷ)",1],["Tỷ trọng",1]],rowsH);
    }
    if(s.includes("top")&&(s.includes("ma ")||s.includes("vat tu")||s.includes("san pham"))){
      const rows=cur().rows,total=sumv(rows);
      const crows=topCodes(rows,10).map((x,i)=>"<tr><td>"+(i+1)+"</td><td>"+esc(x[0])+"</td><td>"+esc((x[1].item||"").slice(0,70))+'</td><td class="num">'+count.format(x[1].q)+'</td><td class="num">'+money(x[1].v)+'</td><td class="num">'+(total?amount.format(x[1].v/total*100):"0")+"%</td></tr>").join("");
      return echo+head()+table([["#"],["Mã vật tư"],["Tên vật tư"],["Số lượng",1],["Giá trị (tỷ)",1],["% tổng",1]],crows);
    }
    let best=-1,bs=0;
    for(const [ws,i] of KW){let sc=0;for(const w of ws)if(s.includes(w))sc++;if(sc>bs){bs=sc;best=i;}}
    if(best>=0&&bs>=2)return echo+AGG[best]();
    return null;
  }
  function askFree(){
    const q=($("aiQ").value||"").trim();
    if(!q)return;
    [...$("aiQList").children].forEach(x=>x.classList.remove("on"));
    const box=$("aiAnswer");
    box.innerHTML='<p class="muted">Đang tổng hợp số liệu…</p>';
    setTimeout(()=>{
      let html=null;
      try{html=routeFree(q);}catch(e){box.innerHTML='<p class="message">Lỗi tổng hợp: '+esc(e&&e.message||e)+"</p>";return;}
      if(html!=null){box.innerHTML=html;logChat(q,box);return;}
      box.innerHTML=fallbackHtml(q);logChat(q,box);
    },30);
  }
  function renderQ(){
    $("aiQList").replaceChildren(...QS.map((q,i)=>{
      const b=document.createElement("button");
      b.type="button";b.className="ai-q";
      const n=document.createElement("span");n.className="n";n.textContent=String(i+1);
      const t=document.createElement("span");t.textContent=q;
      b.append(n,t);
      b.addEventListener("click",()=>{
        [...$("aiQList").children].forEach(x=>x.classList.remove("on"));
        b.classList.add("on");
        const box=$("aiAnswer");
        box.innerHTML='<p class="muted">Đang tổng hợp số liệu…</p>';
        setTimeout(()=>{try{box.innerHTML=AGG[i]();}catch(e){box.innerHTML='<p class="message">Lỗi tổng hợp: '+esc(e&&e.message||e)+"</p>";}},30);
      });
      return b;
    }));
  }
  function wire(){
    $("aiBtn").addEventListener("click",()=>{
      renderQ();
      let hist="";
      try{const L=JSON.parse(localStorage.getItem("dash_vtn/aichat")||"[]");
        if(L.length)hist='<p class="ai-note">Đã hỏi trước đó: '+L.slice(-3).map(x=>esc(x.q)).join(" · ")+" (xóa trong ⚙ Cài đặt).</p>";
      }catch(e){}
      $("aiAnswer").innerHTML='<p class="muted">Bấm một câu hỏi bên trái hoặc gõ câu hỏi tự do — trợ lý tổng hợp số liệu trực tiếp theo kỳ chốt và bộ lọc đang hiển thị.</p>'+hist;
      $("aiDialog").showModal();
    });
    $("aiClose").addEventListener("click",()=>$("aiDialog").close());
    $("aiGo").addEventListener("click",askFree);
    $("aiQ").addEventListener("keydown",e=>{if(e.key==="Enter"){e.preventDefault();askFree();}});
  }
  function riskList(){
    const cfg=CFG.load();
    let rows=cur().rows;
    if(cfg.noTender)rows=rows.filter(r=>!/dau thau/.test(fold(r.item+" "+r.kind+" "+r.name)));
    const total=sumv(rows);
    const o90=sumv(rows.filter(r=>r.age>=1)),o365=sumv(rows.filter(r=>r.age>=3));
    const byP=new Map();for(const r of rows){const g=byP.get(r.name)||{v:0,o:0};g.v+=r.value;if(r.age>=1)g.o+=r.value;byP.set(r.name,g);}
    const list=[...byP.entries()].map(([p,g])=>({p,v:g.v,o:g.o,r:g.v?g.o/g.v*100:0})).sort((a,b)=>b.r-a.r);
    const warn=list.filter(x=>x.r>=cfg.thr.d90y);
    return {cfg,total,o90,o365,list,warn};
  }
  function cvText(){
    const R=riskList(),c=R.cfg;
    if(!R.total)return "Không có dữ liệu trong phạm vi lọc hiện tại — kiểm tra kỳ chốt/bộ lọc rồi bấm «Tạo từ số liệu kỳ chốt» lại.";
    const ky=prettyDate(curIso()),L=[];
    L.push(c.org.capTren.toUpperCase());
    L.push(c.org.donVi.toUpperCase());
    L.push("");
    L.push("Số: "+c.org.soHieu+"/");
    L.push("");
    L.push("V/v: Cảnh báo tồn kho lâu ngày kỳ chốt "+ky);
    L.push("");
    L.push("Kính gửi: Các đơn vị Viettel tỉnh");
    L.push("");
    L.push("Hệ thống kho vật tư kỳ chốt "+ky+" ghi nhận tổng giá trị tồn "+money(R.total)+" tỷ đồng, trong đó có "+money(R.o90)+" tỷ đồng ("+(R.total?amount.format(R.o90/R.total*100):"0")+"%) tồn trên 90 ngày và "+money(R.o365)+" tỷ đồng tồn trên 365 ngày.");
    L.push("");
    if(R.warn.length){
      L.push("Theo ngưỡng cảnh báo (tồn trên 90 ngày: vàng "+c.thr.d90y+"%/đỏ "+c.thr.d90r+"%; trên 365 ngày: vàng "+c.thr.d365y+"%/đỏ "+c.thr.d365r+"%), các đơn vị dưới đây có tỷ lệ tồn trên 90 ngày vượt ngưỡng:");
      L.push("");
      R.warn.slice(0,20).forEach((x,i)=>{
        L.push((i+1)+". "+x.p+": tồn trên 90 ngày "+money(x.o)+" tỷ đồng / tổng tồn "+money(x.v)+" tỷ đồng ("+amount.format(x.r)+"%) — "+(x.r>=c.thr.d90r?"mức cảnh báo đỏ":"mức cảnh báo vàng"));
      });
    }else{
      L.push("Theo ngưỡng cảnh báo hiện hành (tồn trên 90 ngày: vàng "+c.thr.d90y+"%/đỏ "+c.thr.d90r+"%), hiện không có đơn vị nào vượt ngưỡng trong phạm vi lọc.");
    }
    L.push("");
    L.push("Đề nghị lãnh đạo các đơn vị nêu trên:");
    L.push("1. Rà soát nguyên nhân tồn kho lâu ngày đối với từng nhóm vật tư, từng kho.");
    L.push("2. Lập phương án xử lý (sử dụng nội bộ, điều chuyển giữa các kho, đấu thầu, thanh lý…) cho phần tồn trên 90 ngày.");
    L.push("3. Phản hồi bằng văn bản về "+c.org.donVi+" trong thời hạn "+c.org.hanTra+" ngày kể từ ngày ký công văn này.");
    L.push("");
    L.push("Nơi nhận:");
    L.push("- Như trên;");
    L.push("- VT.");
    L.push("");
    L.push(c.org.diaDiem+", ngày .... tháng .... năm ......");
    L.push("");
    L.push("TL. THỦ TRƯỞNG "+c.org.donVi.toUpperCase());
    L.push(c.org.chucDanh.toUpperCase());
    L.push("(Ký, ghi rõ họ tên)");
    return L.join("\n");
  }
  function mailParts(){
    const R=riskList(),c=R.cfg;
    const ky=prettyDate(curIso());
    const subject="Cảnh báo tồn kho lâu ngày — kỳ chốt "+ky;
    const L=[];
    L.push("Kính gửi Quý đơn vị,");
    L.push("");
    L.push("Kỳ chốt "+ky+": tổng tồn "+money(R.total)+" tỷ đồng, trong đó "+money(R.o90)+" tỷ đồng ("+(R.total?amount.format(R.o90/R.total*100):"0")+"%) trên 90 ngày, "+money(R.o365)+" tỷ đồng trên 365 ngày.");
    if(R.warn.length){
      L.push("");
      L.push("Các đơn vị có tỷ lệ tồn trên 90 ngày vượt ngưỡng vàng "+c.thr.d90y+"%:");
      R.warn.slice(0,15).forEach((x,i)=>{
        L.push((i+1)+". "+x.p+": "+money(x.o)+" tỷ / tổng "+money(x.v)+" tỷ ("+amount.format(x.r)+"%)"+(x.r>=c.thr.d90r?" — cảnh báo đỏ":""));
      });
    }else{
      L.push("");
      L.push("Hiện không có đơn vị nào vượt ngưỡng cảnh báo vàng "+c.thr.d90y+"%.");
    }
    L.push("");
    L.push("Đề nghị phản hồi bằng văn bản về "+c.org.donVi+" trong thời hạn "+c.org.hanTra+" ngày kể từ ngày ký công văn.");
    L.push("");
    L.push("Trân trọng,");
    L.push(c.org.capTren+" — "+c.org.donVi);
    return {subject:subject,body:L.join("\n")};
  }
  return {wire,cv:cvText,mail:mailParts};
})();
SAP.wire();
AI.wire();
(function(){
  const esc=(s)=>String(s??"").replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;");
  function fill(){const c=CFG.load();
    $("cfgCapTren").value=c.org.capTren;$("cfgDonVi").value=c.org.donVi;$("cfgDiaDiem").value=c.org.diaDiem;$("cfgChucDanh").value=c.org.chucDanh;$("cfgSoHieu").value=c.org.soHieu;$("cfgHanTra").value=c.org.hanTra;
    $("cfgD90y").value=c.thr.d90y;$("cfgD90r").value=c.thr.d90r;$("cfgD365y").value=c.thr.d365y;$("cfgD365r").value=c.thr.d365r;
    $("cfgNoTender").checked=!!c.noTender;}
  function collect(){const c=CFG.load();
    c.org={capTren:$("cfgCapTren").value.trim(),donVi:$("cfgDonVi").value.trim(),diaDiem:$("cfgDiaDiem").value.trim(),chucDanh:$("cfgChucDanh").value.trim(),soHieu:$("cfgSoHieu").value.trim(),hanTra:Math.max(1,+$("cfgHanTra").value||10)};
    c.thr={d90y:+$("cfgD90y").value||0,d90r:+$("cfgD90r").value||0,d365y:+$("cfgD365y").value||0,d365r:+$("cfgD365r").value||0};
    c.noTender=$("cfgNoTender").checked;
    CFG.save();
    return c;}
  $("cfgBtn").addEventListener("click",()=>{fill();$("cfgStatus").textContent="";$("cfgDialog").showModal();});
  $("cfgSave").addEventListener("click",()=>{
    collect();const st=$("cfgStatus");st.className="cfg-status ok2";st.textContent="✓ Đã lưu cài đặt";});
  $("cfgClearChat").addEventListener("click",()=>{try{localStorage.removeItem("dash_vtn/aichat");}catch(e){}$("cfgDataStatus").textContent="Đã xóa lịch sử hỏi AI.";});
  $("cfgWipe").addEventListener("click",()=>{
    try{localStorage.removeItem("dash_vtn/aichat");localStorage.removeItem("dash_vtn/cfg");localStorage.removeItem("dash_vtn/cfgkey");sessionStorage.removeItem("dash_vtn/cfgkey");}catch(e){}
    $("cfgDataStatus").textContent="Đang xóa dữ liệu đã lưu trên máy…";
    const rq=indexedDB.deleteDatabase("dash_vtn");
    rq.onsuccess=rq.onerror=rq.onblocked=()=>{$("cfgDataStatus").textContent="Đã xóa toàn bộ dữ liệu lưu trên máy (các kỳ đã nhập, cài đặt, lịch sử hỏi AI). Tải lại trang (F5).";};
  });
  $("cfgClose").addEventListener("click",()=>$("cfgDialog").close());
  function flash(btn,msg){const o=btn.textContent;btn.textContent=msg;setTimeout(()=>{btn.textContent=o;},1400);}
  function copyText(v){
    if(navigator.clipboard&&navigator.clipboard.writeText){navigator.clipboard.writeText(v).catch(()=>{});return true;}
    const ta=document.createElement("textarea");ta.value=v;document.body.appendChild(ta);ta.select();let ok=false;try{ok=document.execCommand("copy");}catch(e){}ta.remove();return ok;}
  function tabSwap(cv){$("tabCv").classList.toggle("on",cv);$("tabMail").classList.toggle("on",!cv);$("paneCv").hidden=!cv;$("paneMail").hidden=cv;}
  $("tabCv").addEventListener("click",()=>tabSwap(true));
  $("tabMail").addEventListener("click",()=>tabSwap(false));
  $("dhBtn").addEventListener("click",()=>{
    if(!$("cvText").value.trim())$("cvText").value=AI.cv();
    const m=AI.mail();$("mSub").value=m.subject;
    if(!$("mBody").value.trim())$("mBody").value=m.body;
    $("mStatus").textContent="Nút «Mở Outlook để gửi» mở cửa sổ soạn thư Outlook với người nhận, chủ đề và nội dung đã điền — anh kiểm tra rồi bấm Gửi trong Outlook.";
    tabSwap(true);$("dhDialog").showModal();
  });
  $("dhClose").addEventListener("click",()=>$("dhDialog").close());
  $("cvGen").addEventListener("click",()=>{$("cvText").value=AI.cv();flash($("cvGen"),"✓ Đã tạo");});
  $("cvCopy").addEventListener("click",()=>{copyText($("cvText").value);flash($("cvCopy"),"✓ Đã sao chép");});
  $("cvWord").addEventListener("click",()=>{
    const txt=$("cvText").value||AI.cv();
    const b=new Blob(["\ufeff"+txt],{type:"application/msword"});
    const a=document.createElement("a");a.href=URL.createObjectURL(b);
    a.download="Cong-van-canh-bao-ton-kho.doc";document.body.appendChild(a);a.click();a.remove();
    setTimeout(()=>URL.revokeObjectURL(a.href),4000);
    flash($("cvWord"),"✓ Đã tải");
  });
  $("mGen").addEventListener("click",()=>{const m=AI.mail();$("mSub").value=m.subject;$("mBody").value=m.body;flash($("mGen"),"✓ Đã tạo");});
  $("mCopy").addEventListener("click",()=>{copyText($("mBody").value);flash($("mCopy"),"✓ Đã sao chép");});
  $("mOutlook").addEventListener("click",()=>{
    const m=AI.mail(),to=$("mTo").value.trim(),sub=$("mSub").value||m.subject,body=$("mBody").value||m.body;
    const u="mailto:"+encodeURIComponent(to).replace(/%2C/gi,",")+"?subject="+encodeURIComponent(sub)+"&body="+encodeURIComponent(body);
    $("mStatus").textContent="Đã mở Outlook soạn thư"+(to?" tới "+to:" (chưa có người nhận — anh thêm người nhận trong cửa sổ thư)");
    location.href=u;
  });
})();
window.__dashImport=SAP;
render();
SAP.loadSaved();
SAP.autoSync();
</script></body></html>
