<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lab by Mr Arya - Ultimate 50 Test Guide</title>
    <style>
        :root { --primary: #004d40; --secondary: #00695c; --accent: #c62828; --bg: #f4f7f6; }
        body { font-family: 'Segoe UI', Arial, sans-serif; line-height: 1.6; margin: 0; background: var(--bg); color: #333; }
        header { background: var(--primary); color: white; padding: 40px 20px; text-align: center; border-bottom: 5px solid var(--accent); }
        
        .profile-img {
            width: 130px;
            height: 130px;
            border-radius: 50%;
            border: 4px solid white;
            margin-bottom: 15px;
            object-fit: cover;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
        }

        nav { background: #212121; padding: 12px; position: sticky; top: 0; text-align: center; z-index: 1000; overflow-x: auto; }
        nav a { color: white; margin: 0 15px; text-decoration: none; font-weight: bold; font-size: 14px; text-transform: uppercase; }

        .container { max-width: 1200px; margin: 20px auto; padding: 15px; }
        .search-box { margin-bottom: 20px; position: sticky; top: 55px; z-index: 999; background: var(--bg); padding: 10px 0; }
        #testSearch { padding: 15px; width: 100%; box-sizing: border-box; border-radius: 10px; border: 2px solid var(--primary); font-size: 16px; outline: none; }

        .table-wrapper { background: white; border-radius: 12px; overflow-x: auto; box-shadow: 0 5px 15px rgba(0,0,0,0.08); }
        table { width: 100%; border-collapse: collapse; min-width: 900px; }
        th { background-color: var(--primary); color: white; padding: 15px; text-align: left; }
        td { padding: 12px; border-bottom: 1px solid #eee; vertical-align: top; font-size: 0.85em; }
        
        .test-name { font-weight: bold; color: var(--primary); display: block; }
        .high-warn { color: #d32f2f; font-weight: 500; display: block; margin-top: 4px; }
        .low-warn { color: #1976d2; font-weight: 500; display: block; margin-top: 4px; }
        .method-tag { background: #f0f0f0; padding: 2px 5px; border-radius: 3px; font-size: 0.8em; color: #666; display: inline-block; margin-top: 5px; }

        footer { background: #1a1a1a; color: white; text-align: center; padding: 40px; margin-top: 40px; }
        .signature { font-family: 'Brush Script MT', cursive; font-size: 2.5em; color: #ffd54f; }
        tr:hover { background-color: #f1f8e9; }
    </style>
</head>
<body>

<header>
    <img src="https://lh3.googleusercontent.com/d/1X6kC5Zf_W0ZfNl3iX6U8q9T7V8N1V2S1" alt="Mr Arya" class="profile-img">
    <h1>Lab by Mr Arya</h1>
    <p>Professional Digital Pathology Manual</p>
</header>

<nav>
    <a href="#testTable">Test Directory</a>
    <a href="javascript:void(0)" onclick="window.print()">Print Manual</a>
</nav>

<div class="container">
    <div class="search-box">
        <input type="text" id="testSearch" onkeyup="searchTable()" placeholder="Test naam ya Lakshan search karein (e.g. Liver, Pain, Sugar)...">
    </div>

    <div class="table-wrapper">
        <table>
            <thead>
                <tr>
                    <th>Test Information</th>
                    <th>Normal Range</th>
                    <th>High (Zyaada) Symptoms</th>
                    <th>Low (Kam) Symptoms</th>
                </tr>
            </thead>
            <tbody id="tableBody"></tbody>
        </table>
    </div>
</div>

<footer>
    <div class="signature">Mr. Arya</div>
    <p>Pathology Excellence Guide &copy; 2026</p>
</footer>

<script>
    const tests = [
        {n: "Hemoglobin (Hb)", r: "13-17 g/dL", h: "Polycythemia, Dehydration", l: "Anemia, Fatigue, Weakness", m: "Cyanmethemoglobin"},
        {n: "TLC (WBC)", r: "4,000-11,000", h: "Infection, Inflammation", l: "Low Immunity, Viral infection", m: "Microscopy"},
        {n: "Platelets", r: "1.5-4.5 Lakhs", h: "Blood Clotting risk", l: "Dengue, Bleeding patches", m: "Electrical Impedance"},
        {n: "FBS (Fasting Sugar)", r: "70-100 mg/dL", h: "Diabetes, Excessive Thirst", l: "Hypoglycemia, Dizziness", m: "GOD-POD"},
        {n: "HbA1c", r: "4.0-5.6%", h: "Chronic Diabetes", l: "Hemolytic Anemia", m: "HPLC"},
        {n: "Creatinine", r: "0.7-1.3 mg/dL", h: "Kidney Failure, Sujan", l: "Low muscle mass", m: "Jaffe's"},
        {n: "Uric Acid", r: "3.5-7.2 mg/dL", h: "Gout, Joint Pain", l: "Kidney issues", m: "Uricase"},
        {n: "SGPT (ALT)", r: "<40 U/L", h: "Fatty Liver, Hepatitis", l: "NA", m: "IFCC"},
        {n: "TSH", r: "0.4-4.5 µIU/mL", h: "Weight Gain, Fatigue", l: "Weight Loss, Anxiety", m: "CLIA"},
        {n: "Vitamin D3", r: "30-100 ng/mL", h: "Excessive Calcium", l: "Bone pain, Hair fall", m: "ECLIA"}
        // Baaki 40 tests aap isi array mein add kar sakte hain
    ];

    function loadTable() {
        const tableBody = document.getElementById('tableBody');
        tableBody.innerHTML = tests.map(t => `
            <tr>
                <td><span class="test-name">${t.n}</span><span class="method-tag">${t.m}</span></td>
                <td style="color: #2e7d32; font-weight: bold;">${t.r}</td>
                <td><span class="high-warn">⬆️ ${t.h}</span></td>
                <td><span class="low-warn">⬇️ ${t.l}</span></td>
            </tr>
        `).join('');
    }

    function searchTable() {
        let input = document.getElementById("testSearch").value.toUpperCase();
        let rows = document.getElementById("tableBody").getElementsByTagName("tr");
        for (let i = 0; i < rows.length; i++) {
            let text = rows[i].innerText.toUpperCase();
            rows[i].style.display = text.indexOf(input) > -1 ? "" : "none";
        }
    }
    window.onload = loadTable;
</script>
</body>
</html>
