<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pengajuan Pinjaman KSP SEHATI MAKMUR ABADI</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
        }
        form {
            max-width: 400px;
            margin: auto;
        }
        label {
            display: block;
            margin: 10px 0 5px;
        }
        input, select {
            width: 100%;
            padding: 8px;
            margin-bottom: 10px;
        }
        button {
            padding: 10px;
            background-color: #4CAF50;
            color: white;
            border: none;
            cursor: pointer;
        }
        button:hover {
            background-color: #45a049;
        }
    </style>
</head>
<body>

<h2>Pengajuan Pinjaman KSP SEHATI MAKMUR ABADI</h2>
<form id="loanForm">
    <label for="name">Nama:</label>
    <input type="text" id="name" name="name" required>

    <label for="address">Alamat:</label>
    <input type="text" id="address" name="address" required>

    <label for="phone">Nomor HP:</label>
    <input type="text" id="phone" name="phone" required>

    <label for="motorBrand">Merk Motor:</label>
    <select id="motorBrand" name="motorBrand" required>
        <option value="honda">Honda</option>
        <option value="yamaha">Yamaha</option>
        <option value="suzuki">Suzuki</option>
        <option value="lainnya">Lainnya</option>
    </select>

    <label for="motorType">Jenis Motor:</label>
    <input type="text" id="motorType" name="motorType" required>

    <label for="motorYear">Tahun Motor:</label>
    <input type="number" id="motorYear" name="motorYear" required>

    <label for="loanAmount">Rencana Pengajuan:</label>
    <select id="loanAmount" name="loanAmount" required>
        <option value="2000000">2 Juta</option>
        <option value="2500000">2,5 Juta</option>
        <option value="3000000">3 Juta</option>
        <option value="3500000">3,5 Juta</option>
        <option value="4000000">4 Juta</option>
        <option value="4500000">4,5 Juta</option>
        <option value="5000000">5 Juta</option>
        <option value="5500000">5,5 Juta</option>
        <option value="6000000">6 Juta</option>
        <option value="6500000">6,5 Juta</option>
        <option value="7000000">7 Juta</option>
        <option value="7500000">7,5 Juta</option>
        <option value="8000000">8 Juta</option>
        <option value="8500000">8,5 Juta</option>
        <option value="9000000">9 Juta</option>
        <option value="10000000">10 Juta</option>
    </select>

    <label for="tenor">Tenor Jangka Waktu:</label>
    <select id="tenor" name="tenor" required>
        <option value="6">6 Bulan</option>
        <option value="12">12 Bulan</option>
        <option value="18">18 Bulan</option>
    </select>

    <button type="button" onclick="submitForm()">Ajukan</button>
</form>

<script>
    function submitForm() {
        const name = document.getElementById('name').value;
        const address = document.getElementById('address').value;
        const phone = document.getElementById('phone').value;
        const motorBrand = document.getElementById('motorBrand').value;
        const motorType = document.getElementById('motorType').value;
        const motorYear = document.getElementById('motorYear').value;
        const loanAmount = document.getElementById('loanAmount').value;
        const tenor = document.getElementById('tenor').value;

        const message = `Pengajuan Pinjaman:\nNama: ${name}\nAlamat: ${address}\nNomor HP: ${phone}\nMerk Motor: ${motorBrand}\nJenis Motor: ${motorType}\nTahun Motor: ${motorYear}\nRencana Pengajuan: Rp ${loanAmount}\nTenor: ${tenor} Bulan`;

        const whatsappUrl = `https://wa.me/62895622289778?text=${encodeURIComponent(message)}`;
        window.open(whatsappUrl, '_blank');
    }
</script>

</body>
</html>
