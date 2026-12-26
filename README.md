# Keungan
<!doctype html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Keuangan Pribadi</title>
  <style>
    :root { --bg:#0f172a; --card:#1e293b; --muted:#94a3b8; --text:#f8fafc; --ok:#22c55e; --warn:#f59e0b; --bad:#ef4444; --line:#334155; }
    * { box-sizing: border-box; }
    body { font-family: system-ui, -apple-system, sans-serif; margin: 0; padding: 14px; background: var(--bg); color: var(--text); }
    .wrap { max-width: 680px; margin: 0 auto; }
    .card { background: var(--card); border: 1px solid var(--line); border-radius: 14px; padding: 14px; margin-bottom: 12px; }
    .top { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; }
    h1 { font-size: 18px; margin: 0; }
    h2 { font-size: 15px; margin: 0 0 10px; color: #e2e8f0; }
    .grid3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; text-align: center; }
    .kpi small { color: var(--muted); display: block; font-size: 12px; }
    .kpi strong { font-size: 15px; }
    .row3 { display: grid; grid-template-columns: 1fr 1.5fr 1fr auto; gap: 8px; }
    input, select, button { width: 100%; padding: 10px; border-radius: 10px; border: 1px solid var(--line); background: #0f172a; color: var(--text); font-size: 14px; }
    button { background: #16a34a; border: none; font-weight: 600; cursor: pointer; }
    button.sec { background: #334155; }
    button.blue { background: #2563eb; }
    button.del { background: transparent; color: #fca5a5; border: 1px solid #7f1d1d; padding: 4px 8px; width: auto; font-size: 12px; }
    .cat { margin-bottom: 10px; }
    .cat-head { display: flex; justify-content: space-between; font-size: 13px; margin-bottom: 4px; gap: 8px; }
    .bar { height: 8px; background: #0f172a; border-radius: 999px; overflow: hidden; }
    .fill { height: 100%; background: var(--ok); transition: width .2s; }
    .fill.warn { background: var(--warn); }
    .fill.over { background: var(--bad); }
    .tx { display: flex; justify-content: space-between; align-items: center; padding: 9px 0; border-bottom: 1px solid var(--line); gap: 8px; }
    .tx:last-child { border-bottom: none; }
    .tx small { color: var(--muted); display: block; }
    .plus { color: #4ade80; font-weight: 600; }
    .minus { color: #f87171; font-weight: 600; }
    .actions { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 8px; }
    .actions button { width: auto; padding: 8px 12px; font-size: 13px; }
    @media (max-width: 600px) { .row3 { grid-template-columns: 1fr 1fr; } .row3 button { grid-column: span 2; } }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card top">
      <h1>Keuangan Pribadi</h1>
      <div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap;">
        <input type="month" id="monthFilter" style="width:auto;" />
        <button class="sec" id="resetGajiBtn" style="width:auto;padding:8px 10px;font-size:12px;">Catat Gaji</button>
      </div>
    </div>

    <div class="card grid3">
      <div class="kpi"><small>Pemasukan</small><strong id="kInc" class="plus">Rp0</strong></div>
      <div class="kpi"><small>Pengeluaran</small><strong id="kExp" class="minus">Rp0</strong></div>
      <div class="kpi"><small>Sisa Saldo</small><strong id="kBal">Rp0</strong></div>
    </div>

    <form id="txForm" class="card">
      <h2>Catat Transaksi</h2>
      <div class="row3">
        <select id="txType">
          <option value="expense">Pengeluaran</option>
          <option value="income">Pemasukan</option>
        </select>
        <select id="txCat"></select>
        <input id="txAmt" type="number" min="1" placeholder="Nominal (Rp)" required />
        <button type="submit">Simpan</button>
      </div>
      <div style="margin-top:8px;">
        <input id="txNote" placeholder="Catatan singkat (opsional, mis. warteg siang / pulsa)" />
      </div>
    </form>

    <div id="budgetArea"></div>

    <div class="card">
      <div class="top">
        <h2>Download &amp; Backup</h2>
      </div>
      <div class="actions">
        <button class="blue" id="dlCsvBtn">Download Laporan CSV (Excel)</button>
        <button class="blue" id="dlTxtBtn">Download Ringkasan (.txt)</button>
        <button class="sec" id="exportBtn">Backup JSON</button>
        <button class="sec" id="importBtn">Restore JSON</button>
        <input type="file" id="importFile" accept=".json" hidden />
      </div>
      <small style="color:#94a3b8;display:block;margin-top:8px;">Laporan yang didownload mengikuti bulan yang sedang dipilih di atas.</small>
    </div>

    <div class="card">
      <h2>Riwayat Transaksi</h2>
      <div id="txList" style="margin-top:8px;"></div>
    </div>
  </div>

  <script>
    const GROUPS = [
      {
        title: "1. Pengeluaran tetap",
        items: [
          ["Kontrakan", 450000],
          ["Listrik", 100000],
          ["Beras", 75000],
          ["Rokok", 390000],
          ["Kuota", 125000],
          ["Gas", 22000],
          ["Air minum (2 galon)", 44000],
        ]
      },
      {
        title: "2. Anggaran makan",
        items: [
          ["Makan siang warteg", 450000],
          ["Telur dan lauk makan malam", 200000],
          ["Sayuran dan bahan masakan", 100000],
        ]
      },
      {
        title: "3. Pembagian sisa gaji",
        items: [
          ["Tabungan", 400000],
          ["Wardrobe 2027", 100000],
          ["Jalan-jalan", 150000],
          ["Jajan dan kopi", 50000],
          ["Dana cadangan", 344000],
        ]
      }
    ];

    const KEY = "keuangan_pribadi_bayhaki_v1";
    const fmt = n => "Rp" + Number(n || 0).toLocaleString("id-ID");
    const monthNow = () => new Date().toISOString().slice(0, 7);

    function loadState() {
      const raw = localStorage.getItem(KEY);
      if (raw) return JSON.parse(raw);
      const m = monthNow();
      const init = {
        txs: [
          { id: crypto.randomUUID(), month: m, type: "income", cat: "Gaji / Pemasukan lain", amt: 3000000, note: "Acuan gaji awal", ts: Date.now() }
        ]
      };
      localStorage.setItem(KEY, JSON.stringify(init));
      return init;
    }

    let state = loadState();
    const monthInput = document.getElementById("monthFilter");
    monthInput.value = monthNow();

    function getCurrentSummary() {
      const m = monthInput.value || monthNow();
      const txs = state.txs.filter(t => t.month === m);
      const inc = txs.filter(t => t.type === "income").reduce((a, b) => a + b.amt, 0);
      const exp = txs.filter(t => t.type === "expense").reduce((a, b) => a + b.amt, 0);
      const spentByCat = {};
      txs.filter(t => t.type === "expense").forEach(t => {
        spentByCat[t.cat] = (spentByCat[t.cat] || 0) + t.amt;
      });
      return { m, txs, inc, exp, bal: inc - exp, spentByCat };
    }

    function downloadFile(filename, content, mime) {
      const blob = new Blob([content], { type: mime });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      a.remove();
      URL.revokeObjectURL(a.href);
    }

    function populateCategories() {
      const sel = document.getElementById("txCat");
      const type = document.getElementById("txType").value;
      sel.innerHTML = "";
      if (type === "income") {
        ["Gaji / Pemasukan lain", "Bonus / Lembur", "Lain-lain"].forEach(c => {
          const o = document.createElement("option");
          o.value = c; o.textContent = c;
          sel.appendChild(o);
        });
        return;
      }
      GROUPS.forEach(g => {
        const og = document.createElement("optgroup");
        og.label = g.title;
        g.items.forEach(([name]) => {
          const o = document.createElement("option");
          o.value = name; o.textContent = name;
          og.appendChild(o);
        });
        sel.appendChild(og);
      });
    }

    function saveState() {
      localStorage.setItem(KEY, JSON.stringify(state));
    }

    function render() {
      const { m, txs, inc, exp, bal, spentByCat } = getCurrentSummary();
      document.getElementById("kInc").textContent = fmt(inc);
      document.getElementById("kExp").textContent = fmt(exp);
      document.getElementById("kBal").textContent = fmt(bal);

      const budgetArea = document.getElementById("budgetArea");
      budgetArea.innerHTML = "";
      GROUPS.forEach(g => {
        const totalBudget = g.items.reduce((a, b) => a + b[1], 0);
        const totalSpent = g.items.reduce((a, b) => a + (spentByCat[b[0]] || 0), 0);
        const card = document.createElement("div");
        card.className = "card";
        card.innerHTML = `<div class="top"><h2>${g.title}</h2><small style="color:#94a3b8">${fmt(totalSpent)} / ${fmt(totalBudget)}</small></div>`;
        g.items.forEach(([name, budget]) => {
          const spent = spentByCat[name] || 0;
          const pct = Math.min(100, (spent / budget) * 100);
          const cls = spent > budget ? "over" : pct >= 80 ? "warn" : "";
          const row = document.createElement("div");
          row.className = "cat";
          row.innerHTML = `
            <div class="cat-head"><span>${name}</span><span>${fmt(spent)} / ${fmt(budget)}</span></div>
            <div class="bar"><div class="fill ${cls}" style="width:${pct}%"></div></div>
          `;
          card.appendChild(row);
        });
        budgetArea.appendChild(card);
      });

      const list = document.getElementById("txList");
      list.innerHTML = txs.length ? "" : `<small style="color:#94a3b8">Belum ada transaksi di bulan ${m}.</small>`;
      txs.slice().sort((a, b) => b.ts - a.ts).forEach(t => {
        const el = document.createElement("div");
        el.className = "tx";
        el.innerHTML = `
          <div>
            <strong>${t.cat}</strong>
            <small>${t.note ? t.note + " • " : ""}${new Date(t.ts).toLocaleDateString("id-ID")}</small>
          </div>
          <div style="display:flex;align-items:center;gap:8px;">
            <span class="${t.type === "income" ? "plus" : "minus"}">${t.type === "income" ? "+" : "-"}${fmt(t.amt)}</span>
            <button class="del" data-id="${t.id}">Hapus</button>
          </div>
        `;
        list.appendChild(el);
      });
    }

    document.getElementById("txType").addEventListener("change", populateCategories);
    monthInput.addEventListener("change", render);

    document.getElementById("txForm").addEventListener("submit", e => {
      e.preventDefault();
      state.txs.push({
        id: crypto.randomUUID(),
        month: monthInput.value || monthNow(),
        type: document.getElementById("txType").value,
        cat: document.getElementById("txCat").value,
        amt: Number(document.getElementById("txAmt").value),
        note: document.getElementById("txNote").value.trim(),
        ts: Date.now()
      });
      saveState();
      e.target.reset();
      populateCategories();
      render();
    });

    document.getElementById("txList").addEventListener("click", e => {
      if (!e.target.matches("button.del")) return;
      state.txs = state.txs.filter(t => t.id !== e.target.dataset.id);
      saveState();
      render();
    });

    document.getElementById("resetGajiBtn").addEventListener("click", () => {
      const val = prompt("Nominal gaji / pemasukan bulan ini (Rp):", "3000000");
      const amt = Number(String(val || "").replace(/\D/g, ""));
      if (!amt) return;
      state.txs.push({
        id: crypto.randomUUID(),
        month: monthInput.value || monthNow(),
        type: "income",
        cat: "Gaji / Pemasukan lain",
        amt,
        note: "Input gaji bulanan",
        ts: Date.now()
      });
      saveState();
      render();
    });

    document.getElementById("dlCsvBtn").addEventListener("click", () => {
      const { m, txs, inc, exp, bal, spentByCat } = getCurrentSummary();
      const esc = s => `"${String(s ?? "").replace(/"/g, '""')}"`;
      const lines = [
        ["LAPORAN KEUANGAN BULANAN", m].map(esc).join(","),
        ["Total Pemasukan", inc].join(","),
        ["Total Pengeluaran", exp].join(","),
        ["Sisa Saldo", bal].join(","),
        "",
        ["Kelompok", "Kategori", "Anggaran", "Terpakai", "Sisa Anggaran"].map(esc).join(",")
      ];
      GROUPS.forEach(g => {
        g.items.forEach(([name, budget]) => {
          const spent = spentByCat[name] || 0;
          lines.push([g.title, name, budget, spent, budget - spent].map(esc).join(","));
        });
      });
      lines.push("", ["Tanggal", "Jenis", "Kategori", "Nominal", "Catatan"].map(esc).join(","));
      txs.slice().sort((a, b) => a.ts - b.ts).forEach(t => {
        lines.push([
          new Date(t.ts).toLocaleDateString("id-ID"),
          t.type === "income" ? "Pemasukan" : "Pengeluaran",
          t.cat,
          t.amt,
          t.note || ""
        ].map(esc).join(","));
      });
      downloadFile(`laporan-pengeluaran-${m}.csv`, "\uFEFF" + lines.join("\n"), "text/csv;charset=utf-8");
    });

    document.getElementById("dlTxtBtn").addEventListener("click", () => {
      const { m, txs, inc, exp, bal, spentByCat } = getCurrentSummary();
      const out = [
        `RINGKASAN KEUANGAN BULAN ${m}`,
        `==============================`,
        `Total Pemasukan  : ${fmt(inc)}`,
        `Total Pengeluaran: ${fmt(exp)}`,
        `Sisa Saldo       : ${fmt(bal)}`,
        ``
      ];
      GROUPS.forEach(g => {
        const totalB = g.items.reduce((a, b) => a + b[1], 0);
        const totalS = g.items.reduce((a, b) => a + (spentByCat[b[0]] || 0), 0);
        out.push(`${g.title} (${fmt(totalS)} / ${fmt(totalB)})`);
        g.items.forEach(([name, budget]) => {
          const spent = spentByCat[name] || 0;
          out.push(`- ${name}: ${fmt(spent)} / ${fmt(budget)} (sisa: ${fmt(budget - spent)})`);
        });
        out.push(``);
      });
      out.push(`JUMLAH TRANSAKSI: ${txs.length}`);
      downloadFile(`ringkasan-pengeluaran-${m}.txt`, out.join("\n"), "text/plain;charset=utf-8");
    });

    document.getElementById("exportBtn").addEventListener("click", () => {
      downloadFile(`backup-keuangan-${monthInput.value || monthNow()}.json`, JSON.stringify(state, null, 2), "application/json");
    });

    document.getElementById("importBtn").addEventListener("click", () => document.getElementById("importFile").click());
    document.getElementById("importFile").addEventListener("change", async e => {
      const file = e.target.files[0];
      if (!file) return;
      const parsed = JSON.parse(await file.text());
      if (Array.isArray(parsed.txs)) {
        state = parsed;
        saveState();
        render();
      }
    });

    populateCategories();
    render();
  </script>
</body>
</html>
