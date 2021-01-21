<CMakeLists.txt>
-O2 -O2 -gはどこで？

<Emscripten>
-O0だと起動後にundefinedが出て動かない
WASM=1だと動かない。-s WASM_ASYNC_COMPILATION=0でもダメ

<そのた>
キーマップが106jpでない({が~になる)

<パフォーマンス>
macOS firefox おそい？ キーなどのレスポンスがおそい
macOS safari はやい？ 起動音がでない
macOS chrome ややはやい？ 起動音がでない


artic_callback おそい
nevent_progress draw?
STDOUTへの出力は遅くない。
setTimeoutが描画とオーディオでそれぞれ呼ばれて重複してる？
->emscripten_set_main_loopで解決した？

DOSプロンプトになると遅くなる
chromeでブラウザのメニューがでてるときはおそさがなくなる気がする
->np2kaiがcpuハンドリングをとってる？

exec_allstepが時間かかってる？
メモリアクセスが遅い？ー>配列操作が遅い？

<memo>
emnp21kai.cfg
./sdl/em/compiler.h:#define EMSCRIPTEN_DIR "/emulator/np2kai/"

<おそい関数>
./i386c/ia32/cpu.c:exec_allstep(void)
  ./i386c/cpumem.c:REG8 MEMCALL memp_read8_codefetch(UINT32 address) {

