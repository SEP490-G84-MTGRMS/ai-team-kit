---
id: LL-2026-12-05-710
title: >-
  Lưu ý khi merge FE: Quản lý chi nhánh đang chọn qua useActiveBranchStore
  (sessionStorage) thay cho localStorage + storage event
date: '2026-12-05'
author: Ortus24
scope: frontend
severity: high
resolution: resolved
tags:
  - lesson
  - agent-generated
---

# LL-2026-12-05-710: Lưu ý khi merge FE: Quản lý chi nhánh đang chọn qua useActiveBranchStore (sessionStorage) thay cho localStorage + storage event

## Problem
Khi merge code Frontend từ các nhánh khác vào, các trang cũ hoặc trang mới viết theo pattern cũ có thể vẫn đọc trực tiếp localStorage.getItem('mtgrms_active_branch'), gắn window.addEventListener('storage', ...), hoặc dùng scopedBranchIdOrAll ('ALL') khi mới login — gây ra 4 lỗi: (1) Race condition gọi thừa API GET /branches/products (ALL) lúc mới đăng nhập trước khi dropdown load xong chi nhánh; (2) Mở 2 tab xem 2 chi nhánh bị đá nhau và mất state đang nhập do storage event; (3) Lệch tên chi nhánh / hiển thị 'Toàn hệ thống' cho Nhân viên; (4) Dính ID chi nhánh đã bị xóa trong localStorage gây 404.

## Solution
Checklist bắt buộc khi review & merge code Frontend từ nhánh khác:
1. KHÔNG đọc trực tiếp localStorage.getItem('mtgrms_active_branch') trong các page/component. Phải dùng useBranchScope() hoặc useActiveBranchStore (src/stores/useActiveBranchStore.ts) — dùng sessionStorage theo từng tab + Zustand làm Single Source of Truth.
2. KHÔNG gắn window.addEventListener('storage', ...) cho key 'mtgrms_active_branch' (tránh 2 tab đá nhau).
3. Giữ nguyên gate `isBranchReady` ở StoreOwnerLayout.tsx trước khi render <Outlet /> và giữ `useActiveBranchStore.getState().reset()` trong useAuthStore.ts (khi logout / session expired).
4. Các màn hình thao tác theo 1 chi nhánh cụ thể (như ProductSellingPricePage) dùng `scopedBranchId` + `isBranchReady`, đặt `enabled: Boolean(storeId) && storeId !== 'ALL'`, không cho gọi nhánh `ALL`.
5. Lệnh kiểm tra nhanh sau khi merge: quét toàn bộ MT_GRMS_FRONTEND/src đảm bảo chỉ còn duy nhất `useActiveBranchStore.ts` chạm trực tiếp vào `localStorage` cho key `mtgrms_active_branch`.
