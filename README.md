<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Realisasi MCPU - Database Online Laporan Keuangan</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    
    <!-- React & ReactDOM Standalone -->
    <script src="https://unpkg.com/react@18/umd/react.production.min.js" crossorigin></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js" crossorigin></script>
    <!-- Babel Compiler -->
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

    <!-- Export Libraries: SheetJS (Excel) & jsPDF -->
    <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.5.31/jspdf.plugin.autotable.min.js"></script>

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#f0f9ff',
                            100: '#e0f2fe',
                            400: '#38bdf8',
                            500: '#0ea5e9',
                            600: '#0284c7',
                            700: '#0369a1',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.88);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
        }
        .dark .glass-card {
            background: rgba(15, 23, 42, 0.88);
            backdrop-filter: blur(14px);
            -webkit-backdrop-filter: blur(14px);
        }
        .bg-gradient-light {
            background: linear-gradient(135deg, #e0f2fe 0%, #bae6fd 35%, #f0f9ff 100%);
        }
        .bg-gradient-dark {
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 50%, #0b1329 100%);
        }
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: #94a3b8;
            border-radius: 9999px;
        }
        .dark ::-webkit-scrollbar-thumb {
            background: #475569;
        }
    </style>
</head>
<body class="min-h-screen text-slate-800 dark:text-slate-100 transition-colors duration-300 bg-gradient-light">
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, useMemo } = React;

        // Key LocalStorage
        const STORAGE_KEY = 'MCPU_REALISASI_TRANSACTIONS_V2';

        // Logo SVG Komponen MCPU
        const MCPULogo = () => (
            <svg viewBox="0 0 100 100" className="w-9 h-9 fill-current text-sky-600 dark:text-sky-400">
                <rect width="100" height="100" rx="22" fill="currentColor" fillOpacity="0.15" />
                <path d="M25 70 V30 L50 50 L75 30 V70 M50 55 V75" stroke="currentColor" strokeWidth="8" strokeLinecap="round" strokeLinejoin="round" fill="none"/>
            </svg>
        );

        function App() {
            // State Mode Gelap/Terang
            const [darkMode, setDarkMode] = useState(() => {
                return localStorage.getItem('MCPU_THEME') === 'dark';
            });
            
            // State Data Transaksi - Diambil dari LocalStorage
            const [transactions, setTransactions] = useState(() => {
                try {
                    const savedData = localStorage.getItem(STORAGE_KEY);
                    if (savedData) {
                        return JSON.parse(savedData);
                    }
                } catch (e) {
                    console.error("Gagal membaca data dari LocalStorage:", e);
                }
                // Sample Data Default
                return [
                    { id: 1, date: '2026-11-20', description: 'Dana Anggaran Realisasi Proyek MCPU Tahap I', income: 15000000, expense: 0, note: 'Transfer Kas Anggaran Utama', receiptUrl: null },
                    { id: 2, date: '2026-11-22', description: 'Sewa Cloud Server & Infrastructure Database MCPU', income: 0, expense: 850000, note: 'Tagihan Server AWS & Domain', receiptUrl: null },
                    { id: 3, date: '2026-11-25', description: 'Konsumsi & Biaya Meeting Koordinasi Tim MCPU', income: 0, expense: 425000, note: 'Meeting Evaluasi Realisasi', receiptUrl: null },
                    { id: 4, date: '2026-11-27', description: 'Pendapatan Tambahan Modul Lisensi MCPU', income: 3500000, expense: 0, note: 'Pembelian 5 Lisensi Client', receiptUrl: null }
                ];
            });

            // Search & Filter State
            const [searchTerm, setSearchTerm] = useState('');
            const [filterType, setFilterType] = useState('all'); // 'all', 'income', 'expense'

            // Save Notification State
            const [saveNotification, setSaveNotification] = useState(false);

            // Modal Receipt Preview State
            const [previewReceipt, setPreviewReceipt] = useState(null);

            // Modal Confirm Delete State
            const [deleteConfirmId, setDeleteConfirmId] = useState(null);

            // Toggle Dark Mode Handler
            useEffect(() => {
                if (darkMode) {
                    document.documentElement.classList.add('dark');
                    document.body.className = "min-h-screen text-slate-100 transition-colors duration-300 bg-gradient-dark";
                    localStorage.setItem('MCPU_THEME', 'dark');
                } else {
                    document.documentElement.classList.remove('dark');
                    document.body.className = "min-h-screen text-slate-800 transition-colors duration-300 bg-gradient-light";
                    localStorage.setItem('MCPU_THEME', 'light');
                }
            }, [darkMode]);

            // Auto-Save Effect
            useEffect(() => {
                try {
                    localStorage.setItem(STORAGE_KEY, JSON.stringify(transactions));
                } catch (e) {
                    console.error("Gagal menyimpan data otomatis:", e);
                }
            }, [transactions]);

            // Manual Save Handler
            const handleManualSave = () => {
                try {
                    localStorage.setItem(STORAGE_KEY, JSON.stringify(transactions));
                    setSaveNotification(true);
                    setTimeout(() => setSaveNotification(false), 2500);
                } catch (e) {
                    alert('Gagal menyimpan data ke penyimpanan lokal browser.');
                }
            };

            // Hitung Running Balance (Saldo Berjalan)
            const transactionsWithBalance = useMemo(() => {
                let running = 0;
                return transactions.map((item) => {
                    const inc = Number(item.income) || 0;
                    const exp = Number(item.expense) || 0;
                    running += (inc - exp);
                    return {
                        ...item,
                        runningBalance: running
                    };
                });
            }, [transactions]);

            // Filter Transaksi Berdasarkan Search Term & Jenis
            const filteredTransactions = useMemo(() => {
                return transactionsWithBalance.filter(item => {
                    const matchesSearch = 
                        (item.description || '').toLowerCase().includes(searchTerm.toLowerCase()) ||
                        (item.note || '').toLowerCase().includes(searchTerm.toLowerCase()) ||
                        (item.date || '').includes(searchTerm);

                    if (filterType === 'income') return matchesSearch && item.income > 0;
                    if (filterType === 'expense') return matchesSearch && item.expense > 0;
                    return matchesSearch;
                });
            }, [transactionsWithBalance, searchTerm, filterType]);

            // Form Edit State
            const [editingId, setEditingId] = useState(null);

            // Form Input State
            const [manualForm, setManualForm] = useState({
                date: new Date().toISOString().split('T')[0],
                description: '',
                amount: '',
                type: 'expense',
                note: '',
                receiptUrl: null
            });

            // Format angka dengan titik ribuan
            const formatNumberWithDots = (val) => {
                if (!val && val !== 0) return '';
                const raw = val.toString().replace(/\D/g, '');
                return raw.replace(/\B(?=(\d{3})+(?!\d))/g, '.');
            };

            const parseDotsToNumber = (formattedVal) => {
                if (!formattedVal) return 0;
                return parseFloat(formattedVal.toString().replace(/\./g, '')) || 0;
            };

            const handleAmountChange = (e) => {
                const inputVal = e.target.value;
                const formatted = formatNumberWithDots(inputVal);
                setManualForm(prev => ({ ...prev, amount: formatted }));
            };

            // Format Tanggal ke DD/MM/YYYY
            const formatDateID = (dateStr) => {
                if (!dateStr) return '-';
                const parts = dateStr.split('-');
                if (parts.length === 3) {
                    return `${parts[2]}/${parts[1]}/${parts[0]}`;
                }
                return dateStr;
            };

            // Format Currency IDR
            const formatIDR = (amount) => {
                return new Intl.NumberFormat('id-ID', {
                    style: 'currency',
                    currency: 'IDR',
                    maximumFractionDigits: 0
                }).format(amount || 0);
            };

            // Upload Nota File Handler (Base64)
            const handleReceiptUpload = (e) => {
                const file = e.target.files[0];
                if (file) {
                    if (file.size > 3 * 1024 * 1024) {
                        alert('Ukuran file nota terlalu besar. Maksimal 3MB.');
                        return;
                    }
                    const reader = new FileReader();
                    reader.onloadend = () => {
                        setManualForm(prev => ({ ...prev, receiptUrl: reader.result }));
                    };
                    reader.readAsDataURL(file);
                }
            };

            // Hapus Nota dari Form
            const handleRemoveReceipt = () => {
                setManualForm(prev => ({ ...prev, receiptUrl: null }));
            };

            // Summary ringkasan total
            const summary = useMemo(() => {
                const totalIncome = transactions.reduce((acc, curr) => acc + (Number(curr.income) || 0), 0);
                const totalExpense = transactions.reduce((acc, curr) => acc + (Number(curr.expense) || 0), 0);
                const totalBalance = totalIncome - totalExpense;
                return { totalIncome, totalExpense, totalBalance };
            }, [transactions]);

            // Submit Form Handler (Tambah / Edit)
            const handleFormSubmit = (e) => {
                e.preventDefault();
                const amountNum = parseDotsToNumber(manualForm.amount);
                if (!manualForm.description.trim() || amountNum <= 0) {
                    alert('Mohon isi Uraian Realisasi dan Nominal angka yang valid.');
                    return;
                }

                const isIncome = manualForm.type === 'income';

                if (editingId !== null) {
                    // Update transaksi lama
                    setTransactions(prev => prev.map(t => t.id === editingId ? {
                        ...t,
                        date: manualForm.date,
                        description: manualForm.description.trim(),
                        income: isIncome ? amountNum : 0,
                        expense: !isIncome ? amountNum : 0,
                        note: manualForm.note.trim(),
                        receiptUrl: manualForm.receiptUrl
                    } : t));
                    setEditingId(null);
                } else {
                    // Tambah transaksi baru
                    const newEntry = {
                        id: Date.now(),
                        date: manualForm.date || new Date().toISOString().split('T')[0],
                        description: manualForm.description.trim(),
                        income: isIncome ? amountNum : 0,
                        expense: !isIncome ? amountNum : 0,
                        note: manualForm.note.trim(),
                        receiptUrl: manualForm.receiptUrl
                    };
                    setTransactions(prev => [...prev, newEntry]);
                }

                // Reset form
                setManualForm({
                    date: new Date().toISOString().split('T')[0],
                    description: '',
                    amount: '',
                    type: 'expense',
                    note: '',
                    receiptUrl: null
                });
            };

            // Handler Edit Transaksi
            const handleEdit = (item) => {
                setEditingId(item.id);
                const rawAmount = item.income > 0 ? item.income : item.expense;
                setManualForm({
                    date: item.date,
                    description: item.description,
                    amount: formatNumberWithDots(rawAmount),
                    type: item.income > 0 ? 'income' : 'expense',
                    note: item.note || '',
                    receiptUrl: item.receiptUrl || null
                });
                window.scrollTo({ top: 0, behavior: 'smooth' });
            };

            // Batal Edit
            const handleCancelEdit = () => {
                setEditingId(null);
                setManualForm({
                    date: new Date().toISOString().split('T')[0],
                    description: '',
                    amount: '',
                    type: 'expense',
                    note: '',
                    receiptUrl: null
                });
            };

            // Hapus Transaksi
            const confirmDelete = (id) => {
                setTransactions(prev => prev.filter(t => t.id !== id));
                setDeleteConfirmId(null);
            };

            // Ekspor ke Excel
            const exportToExcel = () => {
                if (typeof XLSX === 'undefined') {
                    alert('Pustaka Excel belum dimuat sempurna.');
                    return;
                }

                const worksheetData = [
                    ["LAPORAN REKAPITULASI REALISASI KEUANGAN MCPU"],
                    [`Tanggal Cetak: ${new Date().toLocaleDateString('id-ID')} ${new Date().toLocaleTimeString('id-ID')}`],
                    [],
                    ["NO", "TANGGAL", "URAIAN REALISASI", "PEMASUKAN (RP)", "PENGELUARAN (RP)", "SALDO (RP)", "KETERANGAN"]
                ];

                transactionsWithBalance.forEach((item, index) => {
                    worksheetData.push([
                        index + 1,
                        formatDateID(item.date),
                        item.description,
                        item.income > 0 ? item.income : 0,
                        item.expense > 0 ? item.expense : 0,
                        item.runningBalance,
                        item.note || '-'
                    ]);
                });

                worksheetData.push([
                    "TOTAL",
                    "-",
                    "REKAPITULASI TOTAL REALISASI MCPU",
                    summary.totalIncome,
                    summary.totalExpense,
                    summary.totalBalance,
                    "-"
                ]);

                const worksheet = XLSX.utils.aoa_to_sheet(worksheetData);
                worksheet['!cols'] = [
                    { wch: 6 },
                    { wch: 14 },
                    { wch: 45 },
                    { wch: 20 },
                    { wch: 20 },
                    { wch: 20 },
                    { wch: 30 }
                ];

                const workbook = XLSX.utils.book_new();
                XLSX.utils.book_append_sheet(workbook, worksheet, "Realisasi MCPU");
                XLSX.writeFile(workbook, `Realisasi_MCPU_${new Date().toISOString().split('T')[0]}.xlsx`);
            };

            // Ekspor Laporan ke PDF
            const exportToPDF = () => {
                if (!window.jspdf || !window.jspdf.jsPDF) {
                    alert('Pustaka PDF belum dimuat sempurna.');
                    return;
                }

                const { jsPDF } = window.jspdf;
                const doc = new jsPDF('landscape', 'mm', 'a4');

                doc.setFontSize(16);
                doc.setFont("helvetica", "bold");
                doc.text("LAPORAN REKAPITULASI REALISASI KEUANGAN MCPU", 14, 15);
                
                doc.setFontSize(10);
                doc.setFont("helvetica", "normal");
                doc.text(`Tanggal Cetak: ${new Date().toLocaleDateString('id-ID')}`, 14, 22);

                const tableBody = transactionsWithBalance.map((item, index) => [
                    index + 1,
                    formatDateID(item.date),
                    item.description,
                    item.income > 0 ? formatIDR(item.income) : '-',
                    item.expense > 0 ? formatIDR(item.expense) : '-',
                    formatIDR(item.runningBalance),
                    item.note || '-'
                ]);

                tableBody.push([
                    'TOTAL',
                    '-',
                    'REKAPITULASI TOTAL REALISASI MCPU',
                    formatIDR(summary.totalIncome),
                    formatIDR(summary.totalExpense),
                    formatIDR(summary.totalBalance),
                    '-'
                ]);

                doc.autoTable({
                    startY: 28,
                    head: [['No', 'Tanggal', 'Uraian Realisasi', 'Pemasukan (Rp)', 'Pengeluaran (Rp)', 'Saldo (Rp)', 'Keterangan']],
                    body: tableBody,
                    theme: 'striped',
                    headStyles: { fillColor: [2, 132, 199] },
                    styles: { fontSize: 8, cellPadding: 3 }
                });

                doc.save(`Laporan_Realisasi_MCPU_${new Date().toISOString().split('T')[0]}.pdf`);
            };

            // Ekspor ke CSV
            const exportToCSV = () => {
                let csvContent = "data:text/csv;charset=utf-8,";
                csvContent += "No,Tanggal,Uraian Realisasi,Pemasukan (Rp),Pengeluaran (Rp),Saldo (Rp),Keterangan\n";
                
                transactionsWithBalance.forEach((item, index) => {
                    const desc = `"${(item.description || '').replace(/"/g, '""')}"`;
                    const note = `"${(item.note || '').replace(/"/g, '""')}"`;
                    csvContent += `${index + 1},${formatDateID(item.date)},${desc},${item.income},${item.expense},${item.runningBalance},${note}\n`;
                });

                csvContent += `TOTAL,-,"REKAPITULASI TOTAL REALISASI MCPU",${summary.totalIncome},${summary.totalExpense},${summary.totalBalance},-\n`;

                const encodedUri = encodeURI(csvContent);
                const link = document.createElement("a");
                link.setAttribute("href", encodedUri);
                link.setAttribute("download", `Laporan_Realisasi_MCPU_${new Date().toISOString().split('T')[0]}.csv`);
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
            };

            // Helper ukuran gambar untuk dokumen PDF Nota
            const getImageDimensions = (url) => {
                return new Promise((resolve) => {
                    const img = new Image();
                    img.onload = () => resolve({ width: img.width, height: img.height });
                    img.onerror = () => resolve({ width: 100, height: 100 });
                    img.src = url;
                });
            };

            // Ekspor Lampiran Nota ke PDF
            const exportReceiptsToPDF = async () => {
                if (!window.jspdf || !window.jspdf.jsPDF) {
                    alert('Pustaka PDF belum siap.');
                    return;
                }

                const itemsWithReceipts = transactionsWithBalance.filter(t => t.receiptUrl);
                if (itemsWithReceipts.length === 0) {
                    alert('Belum ada transaksi yang memiliki lampiran nota/struk.');
                    return;
                }

                const { jsPDF } = window.jspdf;
                const doc = new jsPDF('portrait', 'mm', 'a4');

                doc.setFontSize(16);
                doc.setFont("helvetica", "bold");
                doc.text("DOKUMEN LAMPIRAN NOTA & BUKTI REALISASI MCPU", 14, 15);
                
                doc.setFontSize(10);
                doc.setFont("helvetica", "normal");
                doc.text(`Tanggal Cetak: ${new Date().toLocaleDateString('id-ID')} | Total Nota: ${itemsWithReceipts.length}`, 14, 22);

                const tableBody = itemsWithReceipts.map((item, index) => [
                    index + 1,
                    formatDateID(item.date),
                    item.description,
                    item.income > 0 ? formatIDR(item.income) : formatIDR(item.expense),
                    item.note || 'Lampiran Berkas Struk'
                ]);

                doc.autoTable({
                    startY: 28,
                    head: [['No', 'Tanggal', 'Uraian Realisasi', 'Nominal (Rp)', 'Keterangan']],
                    body: tableBody,
                    theme: 'striped',
                    headStyles: { fillColor: [16, 185, 129] },
                    styles: { fontSize: 9, cellPadding: 3.5 }
                });

                let currentY = doc.lastAutoTable.finalY + 12;

                for (let idx = 0; idx < itemsWithReceipts.length; idx++) {
                    const item = itemsWithReceipts[idx];
                    const maxW = 85;
                    const maxH = 65;

                    const dims = await getImageDimensions(item.receiptUrl);
                    let printW = maxW;
                    let printH = (dims.height / dims.width) * maxW;

                    if (printH > maxH) {
                        printH = maxH;
                        printW = (dims.width / dims.height) * maxH;
                    }

                    if (currentY + printH + 15 > 270) {
                        doc.addPage();
                        currentY = 20;
                    }

                    doc.setFontSize(11);
                    doc.setFont("helvetica", "bold");
                    doc.text(`Nota #${idx + 1}: ${item.description} (${formatDateID(item.date)})`, 14, currentY);
                    currentY += 6;

                    try {
                        doc.addImage(item.receiptUrl, 'PNG', 14, currentY, printW, printH);
                        currentY += printH + 12;
                    } catch (e) {
                        doc.setFontSize(9);
                        doc.setFont("helvetica", "italic");
                        doc.text("[Foto Nota Terlampir]", 14, currentY + 10);
                        currentY += 20;
                    }
                }

                doc.save(`Dokumen_Nota_Realisasi_MCPU_${new Date().toISOString().split('T')[0]}.pdf`);
            };

            return (
                <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
                    {/* HEADER NAVBAR */}
                    <header className="flex flex-col sm:flex-row items-center justify-between gap-4 mb-6">
                        <div className="flex items-center space-x-3">
                            <div className="w-12 h-12 rounded-2xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 flex items-center justify-center p-2 shadow-lg shadow-sky-500/10">
                                <MCPULogo />
                            </div>
                            <div>
                                <h1 className="text-xl sm:text-2xl font-extrabold bg-clip-text text-transparent bg-gradient-to-r from-sky-600 via-blue-600 to-indigo-700 dark:from-sky-400 dark:via-blue-400 dark:to-indigo-300">
                                    Realisasi MCPU
                                </h1>
                                <p className="text-xs text-slate-500 dark:text-slate-400 font-medium">
                                    Database Online & Laporan Keuangan Cerdas
                                </p>
                            </div>
                        </div>

                        {/* Top Action Controls */}
                        <div className="flex items-center gap-3">
                            {saveNotification && (
                                <span className="px-3 py-1.5 rounded-xl bg-emerald-500 text-white text-xs font-semibold animate-pulse flex items-center gap-1.5 shadow-md">
                                    <i className="fa-solid fa-circle-check"></i> Data Tersimpan!
                                </span>
                            )}

                            <button
                                onClick={handleManualSave}
                                className="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold text-xs transition shadow-md shadow-emerald-600/20 flex items-center gap-2"
                                title="Simpan data ke penyimpanan lokal"
                            >
                                <i className="fa-solid fa-floppy-disk"></i> Simpan Data
                            </button>

                            <button
                                onClick={() => setDarkMode(!darkMode)}
                                className="p-2.5 rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-slate-600 dark:text-slate-300 hover:bg-slate-50 dark:hover:bg-slate-700 transition shadow-sm"
                                title="Ganti Mode Gelap / Terang"
                            >
                                <i className={`fa-solid ${darkMode ? 'fa-sun text-amber-400' : 'fa-moon text-sky-600'}`}></i>
                            </button>
                        </div>
                    </header>

                    {/* DASHBOARD STATS CARDS */}
                    <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
                        <div className="glass-card p-4 rounded-2xl border border-emerald-200/60 dark:border-emerald-900/40 shadow-sm relative overflow-hidden">
                            <div className="flex items-center justify-between">
                                <div>
                                    <p className="text-xs font-semibold text-emerald-600 dark:text-emerald-400 uppercase tracking-wider">Total Pemasukan</p>
                                    <h3 className="text-xl font-extrabold text-slate-800 dark:text-slate-100 mt-1">{formatIDR(summary.totalIncome)}</h3>
                                </div>
                                <div className="p-3 bg-emerald-100 dark:bg-emerald-950/60 text-emerald-600 dark:text-emerald-400 rounded-xl">
                                    <i className="fa-solid fa-arrow-down-left text-lg"></i>
                                </div>
                            </div>
                        </div>

                        <div className="glass-card p-4 rounded-2xl border border-rose-200/60 dark:border-rose-900/40 shadow-sm relative overflow-hidden">
                            <div className="flex items-center justify-between">
                                <div>
                                    <p className="text-xs font-semibold text-rose-600 dark:text-rose-400 uppercase tracking-wider">Total Pengeluaran</p>
                                    <h3 className="text-xl font-extrabold text-slate-800 dark:text-slate-100 mt-1">{formatIDR(summary.totalExpense)}</h3>
                                </div>
                                <div className="p-3 bg-rose-100 dark:bg-rose-950/60 text-rose-600 dark:text-rose-400 rounded-xl">
                                    <i className="fa-solid fa-arrow-up-right text-lg"></i>
                                </div>
                            </div>
                        </div>

                        <div className="glass-card p-4 rounded-2xl border border-sky-200/60 dark:border-sky-900/40 shadow-sm relative overflow-hidden">
                            <div className="flex items-center justify-between">
                                <div>
                                    <p className="text-xs font-semibold text-sky-600 dark:text-sky-400 uppercase tracking-wider">Saldo Realisasi Akhir</p>
                                    <h3 className="text-xl font-extrabold text-slate-800 dark:text-slate-100 mt-1">{formatIDR(summary.totalBalance)}</h3>
                                </div>
                                <div className="p-3 bg-sky-100 dark:bg-sky-950/60 text-sky-600 dark:text-sky-400 rounded-xl">
                                    <i className="fa-solid fa-wallet text-lg"></i>
                                </div>
                            </div>
                        </div>
                    </div>

                    {/* FORM INPUT & EDIT TRANSAKSI */}
                    <div className="glass-card p-5 rounded-2xl border border-slate-200 dark:border-slate-700/60 shadow-md mb-6">
                        <div className="flex items-center justify-between mb-3 pb-2 border-b border-slate-200 dark:border-slate-800">
                            <h2 className="text-sm font-bold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                                <i className={`fa-solid ${editingId ? 'fa-pen-to-square text-amber-500' : 'fa-plus-circle text-sky-500'}`}></i>
                                {editingId ? 'Edit Transaksi Realisasi' : 'Input Transaksi Realisasi'}
                            </h2>
                            {editingId && (
                                <button onClick={handleCancelEdit} className="text-xs text-rose-500 hover:underline font-medium">
                                    Batal Edit
                                </button>
                            )}
                        </div>

                        <form onSubmit={handleFormSubmit} className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-6 gap-3 items-end">
                            {/* Switch Jenis */}
                            <div className="md:col-span-1">
                                <label className="block text-[11px] font-semibold text-slate-600 dark:text-slate-400 mb-1">Jenis</label>
                                <select
                                    value={manualForm.type}
                                    onChange={(e) => setManualForm({...manualForm, type: e.target.value})}
                                    className="w-full px-3 py-2 text-xs rounded-xl bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 font-semibold text-slate-800 dark:text-slate-100 focus:ring-2 focus:ring-sky-500 outline-none"
                                >
                                    <option value="expense">🔴 Pengeluaran</option>
                                    <option value="income">🟢 Pemasukan</option>
                                </select>
                            </div>

                            {/* Tanggal */}
                            <div className="md:col-span-1">
                                <label className="block text-[11px] font-semibold text-slate-600 dark:text-slate-400 mb-1">Tanggal</label>
                                <input
                                    type="date"
                                    value={manualForm.date}
                                    onChange={(e) => setManualForm({...manualForm, date: e.target.value})}
                                    className="w-full px-3 py-2 text-xs rounded-xl bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 text-slate-800 dark:text-slate-100 focus:ring-2 focus:ring-sky-500 outline-none"
                                />
                            </div>

                            {/* Uraian Realisasi */}
                            <div className="md:col-span-2">
                                <label className="block text-[11px] font-semibold text-slate-600 dark:text-slate-400 mb-1">Uraian Realisasi</label>
                                <input
                                    type="text"
                                    placeholder="Contoh: Pembelian lisensi software..."
                                    value={manualForm.description}
                                    onChange={(e) => setManualForm({...manualForm, description: e.target.value})}
                                    className="w-full px-3 py-2 text-xs rounded-xl bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 text-slate-800 dark:text-slate-100 focus:ring-2 focus:ring-sky-500 outline-none"
                                />
                            </div>

                            {/* Nominal dengan Titik Ribuan */}
                            <div className="md:col-span-1">
                                <label className="block text-[11px] font-semibold text-slate-600 dark:text-slate-400 mb-1">Nominal (Rp)</label>
                                <input
                                    type="text"
                                    placeholder="0"
                                    value={manualForm.amount}
                                    onChange={handleAmountChange}
                                    className="w-full px-3 py-2 text-xs rounded-xl bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 text-slate-800 dark:text-slate-100 focus:ring-2 focus:ring-sky-500 font-semibold outline-none"
                                />
                            </div>

                            {/* Catatan / Keterangan */}
                            <div className="md:col-span-1">
                                <label className="block text-[11px] font-semibold text-slate-600 dark:text-slate-400 mb-1">Keterangan</label>
                                <input
                                    type="text"
                                    placeholder="Catatan..."
                                    value={manualForm.note}
                                    onChange={(e) => setManualForm({...manualForm, note: e.target.value})}
                                    className="w-full px-3 py-2 text-xs rounded-xl bg-white dark:bg-slate-900 border border-slate-300 dark:border-slate-700 text-slate-800 dark:text-slate-100 focus:ring-2 focus:ring-sky-500 outline-none"
                                />
                            </div>

                            {/* Upload Nota & Submit Button Row */}
                            <div className="md:col-span-6 border-t border-slate-100 dark:border-slate-800/80 pt-3 mt-1 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3">
                                <div className="flex items-center gap-3">
                                    <label className="cursor-pointer px-3 py-1.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 text-xs font-semibold text-slate-700 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700 transition flex items-center gap-1.5">
                                        <i className="fa-solid fa-paperclip text-sky-500"></i>
                                        {manualForm.receiptUrl ? 'Ganti Foto Nota' : 'Unggah Foto Nota'}
                                        <input
                                            type="file"
                                            accept="image/*"
                                            onChange={handleReceiptUpload}
                                            className="hidden"
                                        />
                                    </label>

                                    {manualForm.receiptUrl && (
                                        <div className="flex items-center gap-2 bg-emerald-50 dark:bg-emerald-950/40 px-2.5 py-1 rounded-lg border border-emerald-200 dark:border-emerald-800">
                                            <img src={manualForm.receiptUrl} alt="Preview Nota" className="w-6 h-6 object-cover rounded border border-emerald-300" />
                                            <span className="text-[11px] font-medium text-emerald-700 dark:text-emerald-300">Nota Terlampir</span>
                                            <button type="button" onClick={handleRemoveReceipt} className="text-rose-500 hover:text-rose-700 text-xs ml-1" title="Hapus Nota">
                                                <i className="fa-solid fa-xmark"></i>
                                            </button>
                                        </div>
                                    )}
                                </div>

                                <div className="flex gap-2">
                                    <button
                                        type="submit"
                                        className={`px-5 py-2 rounded-xl text-white font-semibold text-xs transition shadow-md flex items-center gap-2 ${
                                            editingId 
                                                ? 'bg-amber-500 hover:bg-amber-600 shadow-amber-500/20' 
                                                : 'bg-gradient-to-r from-sky-500 to-blue-600 hover:from-sky-600 hover:to-blue-700 shadow-sky-500/20'
                                        }`}
                                    >
                                        <i className={`fa-solid ${editingId ? 'fa-check' : 'fa-plus'}`}></i>
                                        {editingId ? 'Simpan Perubahan' : 'Tambah Realisasi'}
                                    </button>
                                </div>
                            </div>
                        </form>
                    </div>

                    {/* SEARCH, FILTER & EXPORT ACTION BAR */}
                    <div className="flex flex-col md:flex-row items-start md:items-center justify-between mb-4 pb-3 gap-3">
                        {/* Search & Filter Inputs */}
                        <div className="flex flex-wrap items-center gap-2 w-full md:w-auto">
                            <div className="relative flex-1 sm:w-64">
                                <i className="fa-solid fa-magnifying-glass absolute left-3 top-2.5 text-slate-400 text-xs"></i>
                                <input
                                    type="text"
                                    placeholder="Cari uraian / tanggal..."
                                    value={searchTerm}
                                    onChange={(e) => setSearchTerm(e.target.value)}
                                    className="w-full pl-8 pr-3 py-1.5 text-xs rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-slate-800 dark:text-slate-100 focus:ring-2 focus:ring-sky-500 outline-none"
                                />
                            </div>

                            <select
                                value={filterType}
                                onChange={(e) => setFilterType(e.target.value)}
                                className="px-3 py-1.5 text-xs rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 font-semibold text-slate-700 dark:text-slate-300 outline-none"
                            >
                                <option value="all">Semua Jenis</option>
                                <option value="income">🟢 Pemasukan Saja</option>
                                <option value="expense">🔴 Pengeluaran Saja</option>
                            </select>

                            <span className="text-xs px-2.5 py-1 rounded-full font-semibold bg-sky-100 text-sky-700 dark:bg-sky-950 dark:text-sky-300">
                                {filteredTransactions.length} Data
                            </span>
                        </div>

                        {/* Export Buttons */}
                        <div className="flex items-center gap-2 bg-gradient-to-r from-sky-500 to-blue-600 text-white p-1 rounded-xl shadow-sm text-xs">
                            <span className="px-3 py-1 font-semibold text-[11px] flex items-center gap-1.5">
                                <i className="fa-solid fa-file-export"></i> Unduh Laporan:
                            </span>
                            <button onClick={exportToExcel} className="px-2.5 py-1 bg-white/20 hover:bg-white/30 rounded-lg transition font-medium text-[11px]">
                                Excel (.xlsx)
                            </button>
                            <button onClick={exportToPDF} className="px-2.5 py-1 bg-white/20 hover:bg-white/30 rounded-lg transition font-medium text-[11px]">
                                PDF
                            </button>
                            <button onClick={exportToCSV} className="px-2.5 py-1 bg-white/20 hover:bg-white/30 rounded-lg transition font-medium text-[11px]">
                                CSV
                            </button>
                        </div>
                    </div>

                    {/* TABEL UTAMA LAPORAN REALISASI KEUANGAN */}
                    <div className="glass-card rounded-2xl shadow-lg border border-slate-200 dark:border-slate-700/60 overflow-hidden mb-8">
                        <div className="overflow-x-auto">
                            <table className="w-full text-left text-xs text-slate-600 dark:text-slate-300">
                                <thead className="bg-slate-100/80 dark:bg-slate-800/80 uppercase text-[10px] font-bold text-slate-500 dark:text-slate-400 border-b border-slate-200 dark:border-slate-700">
                                    <tr>
                                        <th className="p-3.5 text-center w-12">No</th>
                                        <th className="p-3.5 w-28">Tanggal</th>
                                        <th className="p-3.5">Uraian Realisasi</th>
                                        <th className="p-3.5 text-right text-emerald-600 dark:text-emerald-400">Pemasukan (Rp)</th>
                                        <th className="p-3.5 text-right text-rose-600 dark:text-rose-400">Pengeluaran (Rp)</th>
                                        <th className="p-3.5 text-right text-sky-600 dark:text-sky-400">Saldo (Rp)</th>
                                        <th className="p-3.5">Keterangan</th>
                                        <th className="p-3.5 text-center w-28">Aksi</th>
                                    </tr>
                                </thead>
                                <tbody className="divide-y divide-slate-100 dark:divide-slate-800">
                                    {filteredTransactions.length === 0 ? (
                                        <tr>
                                            <td colSpan="8" className="p-6 text-center text-slate-400">Belum ada data realisasi yang cocok.</td>
                                        </tr>
                                    ) : (
                                        filteredTransactions.map((item, idx) => (
                                            <tr key={item.id} className="hover:bg-sky-50/40 dark:hover:bg-slate-800/40 transition">
                                                <td className="p-3.5 text-center font-medium text-slate-400">{idx + 1}</td>
                                                <td className="p-3.5 font-medium whitespace-nowrap text-slate-700 dark:text-slate-300">{formatDateID(item.date)}</td>
                                                <td className="p-3.5 font-semibold text-slate-800 dark:text-slate-100">
                                                    <div className="flex items-center gap-2">
                                                        <span>{item.description}</span>
                                                        {item.receiptUrl && (
                                                            <button 
                                                                onClick={() => setPreviewReceipt(item.receiptUrl)} 
                                                                className="px-1.5 py-0.5 rounded bg-emerald-100 text-emerald-700 dark:bg-emerald-950 dark:text-emerald-300 text-[10px] font-semibold hover:underline flex items-center gap-1"
                                                                title="Lihat Foto Nota"
                                                            >
                                                                <i className="fa-solid fa-paperclip"></i> Nota
                                                            </button>
                                                        )}
                                                    </div>
                                                </td>
                                                <td className="p-3.5 text-right font-bold text-emerald-600 dark:text-emerald-400">
                                                    {item.income > 0 ? formatIDR(item.income) : '-'}
                                                </td>
                                                <td className="p-3.5 text-right font-bold text-rose-600 dark:text-rose-400">
                                                    {item.expense > 0 ? formatIDR(item.expense) : '-'}
                                                </td>
                                                <td className="p-3.5 text-right font-bold text-sky-600 dark:text-sky-400">
                                                    {formatIDR(item.runningBalance)}
                                                </td>
                                                <td className="p-3.5 text-slate-500 dark:text-slate-400">{item.note || '-'}</td>
                                                <td className="p-3.5 text-center">
                                                    <div className="flex justify-center items-center space-x-1">
                                                        {item.receiptUrl && (
                                                            <a 
                                                                href={item.receiptUrl} 
                                                                download={`Nota_${item.date}_${item.id}.png`}
                                                                className="p-1.5 text-emerald-500 hover:bg-emerald-50 dark:hover:bg-emerald-950/30 rounded"
                                                                title="Unduh Nota Gambar Terpisah"
                                                            >
                                                                <i className="fa-solid fa-download"></i>
                                                            </a>
                                                        )}
                                                        <button onClick={() => handleEdit(item)} className="p-1.5 text-amber-500 hover:bg-amber-50 dark:hover:bg-amber-950/30 rounded" title="Edit">
                                                            <i className="fa-solid fa-pen-to-square"></i>
                                                        </button>
                                                        <button onClick={() => setDeleteConfirmId(item.id)} className="p-1.5 text-rose-500 hover:bg-rose-50 dark:hover:bg-rose-950/30 rounded" title="Hapus">
                                                            <i className="fa-solid fa-trash-can"></i>
                                                        </button>
                                                    </div>
                                                </td>
                                            </tr>
                                        ))
                                    )}
                                </tbody>
                                <tfoot className="bg-slate-100/90 dark:bg-slate-800/90 font-bold border-t-2 border-slate-200 dark:border-slate-700">
                                    <tr>
                                        <td colSpan="3" className="p-3.5 text-right uppercase text-[11px] text-slate-700 dark:text-slate-300">Total Rekapitulasi:</td>
                                        <td className="p-3.5 text-right text-emerald-600 dark:text-emerald-400 font-extrabold">{formatIDR(summary.totalIncome)}</td>
                                        <td className="p-3.5 text-right text-rose-600 dark:text-rose-400 font-extrabold">{formatIDR(summary.totalExpense)}</td>
                                        <td className="p-3.5 text-right text-sky-600 dark:text-sky-400 font-extrabold">{formatIDR(summary.totalBalance)}</td>
                                        <td colSpan="2"></td>
                                    </tr>
                                </tfoot>
                            </table>
                        </div>
                    </div>

                    {/* TABEL KHUSUS DOKUMEN & BUKTI NOTA REALISASI */}
                    <div className="glass-card rounded-2xl shadow-lg border border-emerald-200 dark:border-emerald-900/60 overflow-hidden mb-8">
                        <div className="p-4 bg-emerald-50/70 dark:bg-emerald-950/30 border-b border-emerald-100 dark:border-emerald-900 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                            <div>
                                <h3 className="text-sm font-bold text-emerald-800 dark:text-emerald-300 flex items-center gap-2">
                                    <i className="fa-solid fa-file-invoice text-emerald-500"></i> Tabel Download Berkas & Bukti Nota Realisasi
                                </h3>
                                <p className="text-[11px] text-emerald-600 dark:text-emerald-400">
                                    Kelola & cetak seluruh berkas bukti nota/struk realisasi ke format Dokumen PDF terpadu.
                                </p>
                            </div>

                            <button
                                onClick={exportReceiptsToPDF}
                                className="px-4 py-2 bg-emerald-600 hover:bg-emerald-700 text-white rounded-xl text-xs font-semibold shadow-md flex items-center justify-center gap-2 transition"
                            >
                                <i className="fa-solid fa-file-pdf"></i> Unduh Semua Nota (PDF)
                            </button>
                        </div>

                        <div className="overflow-x-auto">
                            <table className="w-full text-left text-xs text-slate-600 dark:text-slate-300">
                                <thead className="bg-emerald-100/40 dark:bg-emerald-950/40 uppercase text-[10px] font-bold text-emerald-700 dark:text-emerald-400 border-b border-emerald-200 dark:border-emerald-900">
                                    <tr>
                                        <th className="p-3 text-center w-12">No</th>
                                        <th className="p-3 w-28">Tanggal</th>
                                        <th className="p-3">Uraian Realisasi</th>
                                        <th className="p-3 text-right">Nominal (Rp)</th>
                                        <th className="p-3 text-center w-24">Pratinjau</th>
                                        <th className="p-3 text-center w-28">Unduh Nota</th>
                                    </tr>
                                </thead>
                                <tbody className="divide-y divide-slate-100 dark:divide-slate-800">
                                    {transactionsWithBalance.filter(t => t.receiptUrl).length === 0 ? (
                                        <tr>
                                            <td colSpan="6" className="p-5 text-center text-slate-400">Belum ada lampiran nota yang diunggah. Unggah foto nota saat menambah/mengedit transaksi di atas.</td>
                                        </tr>
                                    ) : (
                                        transactionsWithBalance.filter(t => t.receiptUrl).map((item, idx) => (
                                            <tr key={`receipt-${item.id}`} className="hover:bg-emerald-50/30 dark:hover:bg-emerald-950/20 transition">
                                                <td className="p-3 text-center font-medium text-slate-400">{idx + 1}</td>
                                                <td className="p-3 font-medium whitespace-nowrap">{formatDateID(item.date)}</td>
                                                <td className="p-3 font-semibold text-slate-800 dark:text-slate-100">{item.description}</td>
                                                <td className="p-3 text-right font-bold text-slate-700 dark:text-slate-200">
                                                    {item.income > 0 ? formatIDR(item.income) : formatIDR(item.expense)}
                                                </td>
                                                <td className="p-3 text-center">
                                                    <img 
                                                        src={item.receiptUrl} 
                                                        alt="Nota" 
                                                        onClick={() => setPreviewReceipt(item.receiptUrl)}
                                                        className="w-8 h-8 object-cover rounded-lg border border-emerald-300 dark:border-emerald-700 mx-auto cursor-pointer hover:scale-105 transition"
                                                    />
                                                </td>
                                                <td className="p-3 text-center">
                                                    <a 
                                                        href={item.receiptUrl} 
                                                        download={`Nota_${item.date}_${item.id}.png`}
                                                        className="px-2.5 py-1.5 rounded-lg bg-emerald-100 dark:bg-emerald-950 text-emerald-700 dark:text-emerald-300 hover:bg-emerald-200 dark:hover:bg-emerald-900 transition font-semibold text-[11px] flex items-center justify-center gap-1"
                                                    >
                                                        <i className="fa-solid fa-download"></i> Unduh
                                                    </a>
                                                </td>
                                            </tr>
                                        ))
                                    )}
                                </tbody>
                            </table>
                        </div>
                    </div>

                    {/* MODAL PREVIEW NOTA */}
                    {previewReceipt && (
                        <div className="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-4">
                            <div className="bg-white dark:bg-slate-900 rounded-2xl max-w-lg w-full p-4 border border-slate-200 dark:border-slate-800 shadow-2xl relative">
                                <div className="flex items-center justify-between pb-3 mb-3 border-b border-slate-100 dark:border-slate-800">
                                    <h3 className="text-sm font-bold text-slate-800 dark:text-slate-100 flex items-center gap-2">
                                        <i className="fa-solid fa-image text-emerald-500"></i> Pratinjau Foto Nota / Struk
                                    </h3>
                                    <button 
                                        onClick={() => setPreviewReceipt(null)}
                                        className="text-slate-400 hover:text-slate-600 dark:hover:text-slate-200 text-sm p-1"
                                    >
                                        <i className="fa-solid fa-xmark text-lg"></i>
                                    </button>
                                </div>
                                <div className="bg-slate-100 dark:bg-slate-950 rounded-xl overflow-hidden flex items-center justify-center p-2 min-h-[250px] max-h-[70vh]">
                                    <img src={previewReceipt} alt="Nota Full" className="max-w-full max-h-[60vh] object-contain rounded-lg" />
                                </div>
                                <div className="mt-4 flex justify-end gap-2">
                                    <a 
                                        href={previewReceipt} 
                                        download="Bukti_Nota_MCPU.png"
                                        className="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold text-xs transition flex items-center gap-1.5"
                                    >
                                        <i className="fa-solid fa-download"></i> Unduh Gambar Nota
                                    </a>
                                    <button 
                                        onClick={() => setPreviewReceipt(null)}
                                        className="px-4 py-2 rounded-xl bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300 font-semibold text-xs hover:bg-slate-300 dark:hover:bg-slate-700 transition"
                                    >
                                        Tutup
                                    </button>
                                </div>
                            </div>
                        </div>
                    )}

                    {/* MODAL KONFIRMASI HAPUS */}
                    {deleteConfirmId && (
                        <div className="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-4">
                            <div className="bg-white dark:bg-slate-900 rounded-2xl max-w-sm w-full p-5 border border-slate-200 dark:border-slate-800 shadow-2xl">
                                <div className="text-center">
                                    <div className="w-12 h-12 rounded-full bg-rose-100 text-rose-500 flex items-center justify-center mx-auto mb-3 text-xl">
                                        <i className="fa-solid fa-triangle-exclamation"></i>
                                    </div>
                                    <h3 className="text-base font-bold text-slate-800 dark:text-slate-100 mb-1">Konfirmasi Hapus</h3>
                                    <p className="text-xs text-slate-500 dark:text-slate-400 mb-5">Apakah Anda yakin ingin menghapus data realisasi ini secara permanen?</p>
                                    <div className="flex justify-center gap-2">
                                        <button 
                                            onClick={() => confirmDelete(deleteConfirmId)}
                                            className="px-4 py-2 bg-rose-600 hover:bg-rose-700 text-white font-semibold text-xs rounded-xl transition"
                                        >
                                            Ya, Hapus
                                        </button>
                                        <button 
                                            onClick={() => setDeleteConfirmId(null)}
                                            className="px-4 py-2 bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300 font-semibold text-xs rounded-xl hover:bg-slate-300 dark:hover:bg-slate-700 transition"
                                        >
                                            Batal
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    )}
                </div>
            );
        }

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>
