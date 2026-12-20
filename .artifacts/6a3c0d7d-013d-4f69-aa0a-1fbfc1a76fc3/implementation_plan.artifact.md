# Implementation Plan - Add Back Navigation to All Screens

Add a back navigation feature (top app bar with a back arrow button) to all secondary screens, list screens, and detail screens across the application, allowing users to easily return to the previous screen.

## User Review Required

> [!NOTE]
> Root bottom navigation tabs (Dashboard, Transaksi/Penjualan, Laporan, Menu) will remain as top-level destinations, while all sub-screens, list modules (Pelanggan, Supplier, Hutang, Piutang, Rekening, Pembelian, Pengeluaran, Kategori Pengeluaran), and detail/add/edit screens will now feature a TopAppBar with a back navigation button.

## Proposed Changes

### [Navigation & Screens]

#### [MODIFY] [MainScreen.kt](file:///C:/Users/ADVAN USER/StudioProjects/FE-manajemen-keuangan/app/src/main/java/com/example/umkmfinance/ui/navigation/MainScreen.kt)
- Pass `onNavigateBack = { navController.popBackStack() }` to all child screens and detail routes in NavHost (such as `detail_penjualan`, `detail_pembelian`, `detail_piutang`, `detail_hutang`, etc.).

#### [MODIFY] [PelangganScreen.kt](file:///C:/Users/ADVAN USER/StudioProjects/FE-manajemen-keuangan/app/src/main/java/com/example/umkmfinance/ui/pelanggan/PelangganScreen.kt)
- Add `onNavigateBack: () -> Unit = {}` parameter and a `TopAppBar` with `ArrowBack` icon in `PelangganContent`.

#### [MODIFY] [SupplierScreen.kt](file:///C:/Users/ADVAN USER/StudioProjects/FE-manajemen-keuangan/app/src/main/java/com/example/umkmfinance/ui/supplier/SupplierScreen.kt)
- Add `onNavigateBack: () -> Unit = {}` parameter and a `TopAppBar` with `ArrowBack` icon in `SupplierContent`.

#### [MODIFY] [HutangScreen.kt](file:///C:/Users/ADVAN USER/StudioProjects/FE-manajemen-keuangan/app/src/main/java/com/example/umkmfinance/ui/hutang/HutangScreen.kt)
- Add `onNavigateBack: () -> Unit = {}` parameter and a `TopAppBar` with `ArrowBack` icon in `HutangContent`.

#### [MODIFY] [PiutangScreen.kt](file:///C:/Users/ADVAN USER/StudioProjects/FE-manajemen-keuangan/app/src/main/java/com/example/umkmfinance/ui/piutang/PiutangScreen.kt)
- Add `onNavigateBack: () -> Unit = {}` parameter and a `TopAppBar` with `ArrowBack` icon in `PiutangContent`.

#### [MODIFY] [RekeningScreen.kt](file:///C:/Users/ADVAN USER/StudioProjects/FE-manajemen-keuangan/app/src/main/java/com/example/umkmfinance/ui/rekening/RekeningScreen.kt)
- Add `onNavigateBack: () -> Unit = {}` parameter and a `TopAppBar` with `ArrowBack` icon in `RekeningContent`.

#### [MODIFY] [PembelianScreen.kt](file:///C:/Users/ADVAN USER/StudioProjects/FE-manajemen-keuangan/app/src/main/java/com/example/umkmfinance/ui/pembelian/PembelianScreen.kt)
- Add `onNavigateBack: () -> Unit = {}` parameter and a `TopAppBar` with `ArrowBack` icon in `PembelianContent`.

#### [MODIFY] [KategoriPengeluaranScreen.kt](file:///C:/Users/ADVAN USER/StudioProjects/FE-manajemen-keuangan/app/src/main/java/com/example/umkmfinance/ui/kategori_pengeluaran/KategoriPengeluaranScreen.kt)
- Add `onNavigateBack: () -> Unit = {}` parameter and a `TopAppBar` with `ArrowBack` icon.

#### [MODIFY] [PengeluaranScreen.kt](file:///C:/Users/ADVAN USER/StudioProjects/FE-manajemen-keuangan/app/src/main/java/com/example/umkmfinance/ui/pengeluaran/PengeluaranScreen.kt)
- Add `onNavigateBack: () -> Unit = {}` parameter and a `TopAppBar` with `ArrowBack` icon in `PengeluaranContent`.

#### [MODIFY] Detail Screens (`DetailPenjualanScreen.kt`, `DetailPembelianScreen.kt`, `DetailPiutangScreen.kt`, `DetailHutangScreen.kt`)
- Add `TopAppBar` with `ArrowBack` icon calling `onNavigateBack` if not already present.

## Verification Plan

### Automated Tests
- Run Gradle build to verify compilation (`app:assembleDebug`).

### Manual Verification
- Verify that clicking the back button on any sub-screen successfully pops the back stack and returns to the previous screen.
