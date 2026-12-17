# Nguyễn Đình Nhật Nguyên

FPGA Intern at FPT Telecom · Computer Engineering, UIT (VNU-HCM)

<table>
  <tr>
    <th width="50%">English</th>
    <th width="50%">Tiếng Việt</th>
  </tr>
  <tr>
    <td valign="top">
      Fourth-year Computer Engineering student at UIT, VNU-HCM, specialising in IC and hardware design (GPA 7.65). FPGA intern at FPT Telecom, working on an AI chip project.
    </td>
    <td valign="top">
      Sinh viên năm 4 ngành Kỹ thuật Máy tính, chuyên ngành Thiết kế vi mạch và phần cứng tại UIT (GPA 7.65). Đang thực tập FPGA tại FPT Telecom trong dự án AI chip.
    </td>
  </tr>
</table>

**Tools:** Verilog, SystemVerilog and UVM, C/C++, Intel Quartus, ModelSim and Questa, Synopsys Custom Compiler and HSPICE, Git

## Projects / Dự án

<table>
  <tr>
    <th width="50%">English</th>
    <th width="50%">Tiếng Việt</th>
  </tr>
  <tr>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/UVM-IP-Verification">UVM-IP-Verification</a></b><br>
      Index of 6 repositories: UVM testbenches for 30 small IP blocks (UART, SPI, I2C, FIFO, CDC, APB and AXI-Lite peripherals...) and a reusable VIP with APB (master, slave, uvm_reg adapter), UART, SPI and I2C agents. Each block has a spec, a test plan, a reference model, SVA, coverage and runs with a deliberately injected bug. Latest regression: 68 of 68 normal runs pass, 66 of 66 bug runs caught (<a href="https://nguyendinhnhatnguyen.github.io/UVM-IP-Verification/">dashboard</a>). The UART and SPI testbenches started as assignments for Special Topics in IC System Design 2 (CE435).
    </td>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/UVM-IP-Verification">UVM-IP-Verification</a></b><br>
      Mục lục của 6 repo: Testbench UVM cho 30 khối IP nhỏ (UART, SPI, I2C, FIFO, CDC, ngoại vi APB và AXI-Lite...) và một bộ VIP dùng lại được, gồm agent APB (master, slave, adapter uvm_reg), UART, SPI và I2C. Mỗi khối có spec, test plan, mô hình tham chiếu, SVA, coverage và có bài chạy với lỗi được cài sẵn để kiểm tra testbench bắt được lỗi. Lần chạy regression gần nhất: 68 trên 68 bài chạy thường đạt, 66 trên 66 lỗi cài sẵn bị bắt (xem <a href="https://nguyendinhnhatnguyen.github.io/UVM-IP-Verification/">dashboard</a>). Phần UART và SPI bắt đầu từ bài tập môn Chuyên đề thiết kế hệ vi mạch 2 (CE435).
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/RISCV-Dual-Core-Learning">RISCV-Dual-Core-Learning</a></b><br>
      Project 1 (CE201): two single-cycle RISC-V (RV32I subset) cores sharing memory through a 2x3 crossbar with round-robin arbitration and a hardware mutex.
    </td>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/RISCV-Dual-Core-Learning">RISCV-Dual-Core-Learning</a></b><br>
      Đồ án 1 (CE201): Hai lõi RISC-V đơn chu kỳ (một phần RV32I) dùng chung bộ nhớ qua crossbar 2x3, phân xử xoay vòng, có hardware mutex.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/16-bit-Simple-ISA-Microprocessor-Design">16-bit-Simple-ISA-Microprocessor-Design</a></b><br>
      Group project for Digital Logic Design (CE118): a 16-bit CPU with its own ISA, single-cycle and 5-stage pipeline, as Quartus schematics. I later rewrote both CPUs in Verilog.
    </td>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/16-bit-Simple-ISA-Microprocessor-Design">16-bit-Simple-ISA-Microprocessor-Design</a></b><br>
      Đồ án nhóm môn Thiết kế luận lý số (CE118): CPU 16-bit với tập lệnh riêng, bản đơn chu kỳ và bản pipeline 5 tầng, vẽ bằng schematic trên Quartus. Sau đó tôi tự viết lại cả hai CPU bằng Verilog.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/FPGA-VGA-Game-Console">FPGA-VGA-Game-Console</a></b><br>
      Course project for Digital System Design with HDL (CE213): seven arcade games in Verilog on the DE2 board, drawn on VGA pixel by pixel without a frame buffer (about 32% of the EP2C35, no block RAM).
    </td>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/FPGA-VGA-Game-Console">FPGA-VGA-Game-Console</a></b><br>
      Đồ án môn Thiết kế hệ thống số với HDL (CE213): Bảy game arcade viết bằng Verilog trên kit DE2, vẽ ra VGA theo từng điểm ảnh, không dùng frame buffer (khoảng 32% tài nguyên EP2C35, không dùng block RAM).
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/Smart-Podium-System">Smart-Podium-System</a></b><br>
      Group project for Computer Systems Engineering (CE410): a smart lecture podium. RFID login for lecturers and classroom device control, with a Raspberry Pi running Qt/QML and D-Bus services, an STM32 driving the relays over UART, and an MQTT server with a web dashboard.
    </td>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/Smart-Podium-System">Smart-Podium-System</a></b><br>
      Đồ án nhóm môn Kỹ thuật hệ thống máy tính (CE410): Bục giảng thông minh. Giảng viên quẹt thẻ RFID để mở khóa và điều khiển thiết bị trong phòng học. Hệ thống gồm Raspberry Pi chạy Qt/QML và các service D-Bus, STM32 điều khiển relay qua UART, cùng server MQTT và web dashboard.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/Custom-IC-DFF-90nm-CMOS">Custom-IC-DFF-90nm-CMOS</a></b><br>
      Course project for Digital IC Design (CE222): full-custom master-slave D flip-flop on 90 nm CMOS, three latch designs compared, layout, post-layout Fmax 5.65 GHz.
    </td>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/Custom-IC-DFF-90nm-CMOS">Custom-IC-DFF-90nm-CMOS</a></b><br>
      Đồ án môn Thiết kế vi mạch số (CE222): D flip-flop master-slave thiết kế full-custom trên CMOS 90 nm. So sánh ba kiểu latch, vẽ layout, Fmax sau layout đạt 5.65 GHz.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/CMOS-2Bit-Synchronous-Counter">CMOS-2Bit-Synchronous-Counter</a></b><br>
      Lab for Digital IC Design (CE222): full-custom 2-bit counter built from gates up to JK flip-flops, with pre- and post-layout timing.
    </td>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/CMOS-2Bit-Synchronous-Counter">CMOS-2Bit-Synchronous-Counter</a></b><br>
      Bài lab môn Thiết kế vi mạch số (CE222): Bộ đếm 2-bit thiết kế full-custom, dựng từ cổng logic lên JK flip-flop, có mô phỏng timing trước và sau layout.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/my-cva6-custom">my-cva6-custom</a></b><br>
      A small SystemC/TLM virtual platform around the riscv-vp RV32 ISS, with UART, timer and interrupt.
    </td>
    <td valign="top">
      <b><a href="https://github.com/NguyenDinhNhatNguyen/my-cva6-custom">my-cva6-custom</a></b><br>
      Virtual platform nhỏ viết bằng SystemC/TLM, lõi là bộ mô phỏng RV32 của riscv-vp, có UART, timer và ngắt.
    </td>
  </tr>
</table>

Embedded and other projects / Dự án nhúng và dự án khác:

- [Two-Wheeled-Self-Balancing-Robot](https://github.com/NguyenDinhNhatNguyen/Two-Wheeled-Self-Balancing-Robot): STM32, FreeRTOS. Embedded System Design / Thiết kế hệ thống nhúng (CE224)
- [STM32-NeoPixel-Light-Show-Audio-Spectrum](https://github.com/NguyenDinhNhatNguyen/STM32-NeoPixel-Light-Show-Audio-Spectrum): STM32. Microprocessors and Microcontrollers / Vi xử lý - Vi điều khiển (CE103)
- [Auto-Door](https://github.com/NguyenDinhNhatNguyen/Auto-Door): STM32. Electronic Devices and Circuits / Các thiết bị và mạch điện tử (CE124)
- [ESP32-HUB75-Library-Occupancy-Display](https://github.com/NguyenDinhNhatNguyen/ESP32-HUB75-Library-Occupancy-Display): ESP32, Wokwi

<p align="center">
  <img src="https://github-readme-stats-fast.vercel.app/api?username=NguyenDinhNhatNguyen&show_icons=true&theme=radical" alt="GitHub stats">
  <img src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=NguyenDinhNhatNguyen&layout=compact&theme=radical" alt="Top languages">
</p>
