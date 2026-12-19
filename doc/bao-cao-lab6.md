# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Pham Ngoc Hai  MSSV: 77482503642

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua:
  ERROR: Latch inferred for signal `\mul16.\tong' from always_comb process.

- Dong RTL sai va cach sua:
  Dong sai: if (mplier[0]) tong = acc + mcand;
  Cach sua: tong = acc + mcand;
  Bo dieu kien de tong luon duoc gan gia tri, tranh sinh latch.

- Vi sao smoke test va tb_mul16 van PASS voi ban loi:
  acc chi su dung tong khi mplier[0] = 1.
  Khi do tong da duoc gan gia tri dung nen ket qua mo phong van dung.

- Sau khi sua - tong so cell (Number of cells): 364

- Sau khi sua - so flip-flop / so latch:
  Flip-flop: 87
  Latch: 0
## Buoc 3 - Chay flow

- Ten thu muc run: RUN_2026-12-19_09-03-19
- Thoi gian chay (phut): 0.92 phut (55.27 giay)
- Flow ket thuc voi dong nao: Flow complete.
## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | 735 |
| Dien tich cell (um^2) | 5793.06 |
| Dien tich die (um^2) | 14202.6 |
| Setup worst slack (ns) | 13.283 |
| Hold worst slack (ns) | 0.1033 |
| So vi pham setup / hold | 0 / 0 |

Thu chu ky ngan (CLOCK_PERIOD = ..3.. ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | -2.7164 |
| So vi pham setup | 256(Overall) |
| Goc PVT xau nhat (setup) | max_ss_100C_1v60 |

- Tan so toi da uoc luong (MHz): 148.9
So sanh hai chu ky clock:

| Chi so | 20 ns | 3 ns |
|---|---:|---:|
| So cell | 735 | 840 |
| Dien tich cell (um^2) | 5793.06 | 7100.56 |
| Setup worst slack (ns) | 13.283 | -2.7164 |

Nhan xet:
Khi giam chu ky clock xuong 3 ns, so cell tang 105
va dien tich cell tang 1307.50 um^2.
Setup slack am cho thay mach chua dat yeu cau timing 3 ns.
Cau hinh nop bai da duoc tra ve 20 ns.
## Buoc 5 - Layout

- Kich thuoc die (um x um): 113.935 x 124.655

- Mo ta ngan:
  Cac cong I/O duoc bo tri doc bien die.
  Cac standard cell duoc dat thanh hang trong vung loi.
  Cac lop kim loai duoc su dung de ket noi tin hieu
  va cap nguon cho cac cell.
  Mang clock duoc tao de phan phoi clk den cac flip-flop.
## Buoc 6 - DRC va LVS

- So loi DRC Magic:0
- So loi DRC KLayout:0
- Dong ket luan cua Netgen LVS:Circuits match uniquely
- So vi pham antenna:0
