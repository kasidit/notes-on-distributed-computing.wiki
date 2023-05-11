# การติดตั้งและทดลองใช้ llama และ alpaca models

ในสมุดโน๊ตนี้ เราจะกล่าวถึงการติดตั้ง llama.cpp และนำ alpaca model มาใช้กับ llama.cpp เพื่อรัน chatbot บน vm ที่รันอยู่บนระบบ OpenStack แต่อย่างไรก็ตาม ผู้อ่านทุกท่านสามารถติดตั้งและรันมันได้บนระบบ Linux ทั่วไป

ในการรันโมเดล ผู้อ่านควรใช้มีคอมพิวเตอร์ที่มีจำนวน vcpu ตั้งแต่ 8 cores หรือมากกว่านั้น และ ram อย่างน้อย 6 GB ขึ้นไป

## 1. ติดตั้งเครื่องมือ

ก่อนอื่นต้องเปลี่ยน ubuntu repository จากเดิมในไฟล์ /etc/apt/sources.list ดังนี้ 
<pre>
On host: 
$ cd /etc/apt
$ sudo cp sources.list sources.list.orig
</pre>
สมมุติว่า ubuntu repository ปัจจุบันคือ http://nova.clouds.archive.ubuntu.com เราจะเปลี่ยนมันให้เป็น http://th.archive.ubuntu.com ด้วยคำสั่ง 
<pre>
On host: 
$ pwd 
/etc/apt
$ sudo sed -i "s/nova.clouds.arch/th.arch/g" sources.list
$ sudo apt update
</pre>

ติดตั้ง build-essential และ openblas
<pre>
On host: 
$ cd
$ sudo apt update
$ sudo apt install build-essential git
$ sudo apt-get install libopenblas-dev
</pre>

## 2. ติดตั้ง llama.cpp

หลังจากนั้น ผู้อ่านสามารถทำตามขั้นตอนที่ <a href="https://github.com/ggerganov/llama.cpp">https://github.com/ggerganov/llama.cpp</a> เพื่อติดตั้งซอฟต์แวร์ ดังนี้
<pre>
On host: 
$ git clone https://github.com/ggerganov/llama.cpp
$ cd llama.cpp
$
$ $ ls
CMakeLists.txt  SHA256SUMS               examples      ggml-opencl.c  llama.cpp  prompts
LICENSE         build.zig                flake.lock    ggml-opencl.h  llama.h    requirements.txt
Makefile        convert-lora-to-ggml.py  flake.nix     ggml.c         media      scripts
Package.swift   convert-pth-to-ggml.py   ggml-cuda.cu  ggml.h         models     spm-headers
README.md       convert.py               ggml-cuda.h   llama-util.h   pocs       tests
$ 
</pre>
ในอันดับถัดไป ผู้อ่านจะ compile และติดตั้ง llama.cpp 
<pre>
$ make LLAMA_OPENBLAS=1
...
I llama.cpp build info: 
I UNAME_S:  Linux
I UNAME_P:  x86_64
I UNAME_M:  x86_64
I CFLAGS:   -I.              -O3 -std=c11   -fPIC -DNDEBUG -Wall -Wextra -Wpedantic -Wcast-qual -Wdouble-promotion -Wshadow -Wstrict-prototypes -Wpointer-arith -pthread -march=native -mtune=native -DGGML_USE_OPENBLAS -I/usr/local/include/openblas
I CXXFLAGS: -I. -I./examples -O3 -std=c++11 -fPIC -DNDEBUG -Wall -Wextra -Wpedantic -Wcast-qual -Wno-unused-function -Wno-multichar -pthread -march=native -mtune=native
...
<snip>
...
g++ -I. -I./examples -O3 -std=c++11 -fPIC -DNDEBUG -Wall -Wextra -Wpedantic -Wcast-qual -Wno-unused-function -Wno-multichar -pthread -march=native -mtune=native examples/embedding/embedding.cpp ggml.o llama.o common.o -o embedding  -lopenblas
g++ -I. -I./examples -O3 -std=c++11 -fPIC -DNDEBUG -Wall -Wextra -Wpedantic -Wcast-qual -Wno-unused-function -Wno-multichar -pthread -march=native -mtune=native pocs/vdot/vdot.cpp ggml.o -o vdot  -lopenblas
$ 
$ ls
CMakeLists.txt  build-info.h             embedding     ggml-opencl.c  llama.cpp  perplexity        scripts
LICENSE         build.zig                examples      ggml-opencl.h  llama.h    pocs              spm-headers
Makefile        common.o                 flake.lock    ggml.c         llama.o    prompts           tests
Package.swift   convert-lora-to-ggml.py  flake.nix     ggml.h         main       quantize          vdot
README.md       convert-pth-to-ggml.py   ggml-cuda.cu  ggml.o         media      quantize-stats
SHA256SUMS      convert.py               ggml-cuda.h   llama-util.h   models     requirements.txt
$ 
</pre>

## 3. ดาวน์โหลด [ggml-alpaca-7b-q4.bin](https://huggingface.co/Sosaka/Alpaca-native-4bit-ggml/blob/main/ggml-alpaca-7b-q4.bin)

เราจะดาวน์โหลด alpaca model ของนักวิจัยที่ stanford มาใช้งาน ผู้อ่านสามารถศึกษารายละเอียดของ alpaca ได้ที่  <a href="https://crfm.stanford.edu/2023/03/13/alpaca.html">https://crfm.stanford.edu/2023/03/13/alpaca.html</a> และผู้อ่านสามารถดาวน์โหลด model ได้จาก <a href="https://github.com/antimatter15/alpaca.cpp">https://github.com/antimatter15/alpaca.cpp</a> ที่ link [ggml-alpaca-7b-q4.bin](https://huggingface.co/Sosaka/Alpaca-native-4bit-ggml/blob/main/ggml-alpaca-7b-q4.bin)
<p>
สำหรับ นศ ที่ใช้ OpenStack Cloud นศ สามารถใช้ sftp เข้าไปที่ ubuntu@172.16.151.63 (ใช้ username password เดียวกับที่แจ้งใน assignment) แล้ว get ไฟล์ดังนี้ 
<pre>
On host: 
$ pwd
$HOME/llama.cpp
$ ls models
ggml-vocab.bin
$ sftp ubuntu@172.16.151.63
...
sftp> ls
alpaca     llama.cpp  
sftp> cd llama.cpp/models
sftp> ls
ggml-alpaca-7b-q4.bin    ggml-vocab.bin           
sftp> get ggml-alpaca-7b-q4.bin
Fetching /home/ubuntu/llama.cpp/models/ggml-alpaca-7b-q4.bin to ggml-alpaca-7b-q4.bin
/home/ubuntu/llama.cpp/models/ggml-alpaca-7b-q4.bin                                         100% 4018MB  55.9MB/s   01:11    
sftp> exit
$
</pre>

## 4. ติดตั้ง ggml-alpaca-7b-q4.bin ในไดเรกทอรี่ models 

<pre>
On host: 
$ pwd
$HOME/llama.cpp
$ mv ggml-alpaca-7b-q4.bin models
$ ls models
ggml-alpaca-7b-q4.bin  ggml-vocab.bin
$
</pre>

## 5. ลองรัน alpaca 

<pre>
On host: 
$ pwd
$HOME/llama.cpp

<b>$ ./examples/alpaca.sh </b>
...
main: build = 522 (fe60904)
main: seed  = 1683569539
llama.cpp: loading model from ./models/ggml-alpaca-7b-q4.bin
llama.cpp: can't use mmap because tensors are not aligned; convert to new format to avoid this
llama_model_load_internal: format     = 'ggml' (old version with low tokenizer quality and no mmap support)
llama_model_load_internal: n_vocab    = 32000
llama_model_load_internal: n_ctx      = 2048
llama_model_load_internal: n_embd     = 4096
llama_model_load_internal: n_mult     = 256
llama_model_load_internal: n_head     = 32
llama_model_load_internal: n_layer    = 32
llama_model_load_internal: n_rot      = 128
llama_model_load_internal: ftype      = 2 (mostly Q4_0)
llama_model_load_internal: n_ff       = 11008
llama_model_load_internal: n_parts    = 1
llama_model_load_internal: model size = 7B
llama_model_load_internal: ggml ctx size = 4113748.20 KB
llama_model_load_internal: mem required  = 5809.33 MB (+ 1026.00 MB per state)
...................................................................................................
.
llama_init_from_file: kv self size  = 1024.00 MB

system_info: n_threads = 7 / 16 | AVX = 1 | AVX2 = 0 | AVX512 = 0 | AVX512_VBMI = 0 | AVX512_VNNI = 0 | FMA = 0 | NEON = 0 | ARM_FMA = 0 | F16C = 1 | FP16_VA = 0 | WASM_SIMD = 0 | BLAS = 1 | SSE3 = 1 | VSX = 0 | 
main: interactive mode on.
Reverse prompt: '### Instruction:

'
sampling: repeat_last_n = 64, repeat_penalty = 1.100000, presence_penalty = 0.000000, frequency_penalty = 0.000000, top_k = 10000, tfs_z = 1.000000, top_p = 0.950000, typical_p = 1.000000, temp = 0.200000, mirostat = 0, mirostat_lr = 0.100000, mirostat_ent = 5.000000
generate: n_ctx = 2048, n_batch = 256, n_predict = -1, n_keep = 23


== Running in interactive mode. ==
 - Press Ctrl+C to interject at any time.
 - Press Return to return control to LLaMa.
 - If you want to submit another line, end your input in '\'.

 Below is an instruction that describes a task. Write a response that appropriately completes the request.
> 
</pre>

ระบบจะรอรับข้อมูล chat จากผู้ใช้ ซึ่งผู้เขียนได้ลองดังนี้ 
<pre>
<i>> what is the capital of thailand?</i>
<b>The capital of Thailand is Bangkok.</b>

<i>> Bangkok is too hot. I want to move to Mars. Is it a good idea to move there to stay away from the heat? </i>
<b>Moving to Mars would certainly be an adventure, but it might not be the best way to escape the heat in Bangkok. The temperature on Mars is around -200°C (-328°F), so you'd need a lot of protection from the cold and a good supply of oxygen. It may also be difficult to find suitable living conditions, as there are no existing human settlements on the planet.</b>

<i>> Would it be possible to play ski there?</i>
<b>Yes, it is possible to play ski there. Depending on the location, there may be ski resorts or other facilities where you can go and enjoy the sport. You will need to check local conditions before planning a trip. </b>

<i>> Is there ski resort on Mars? </i>
<b>No, there is not currently a ski resort on Mars. However, there are plans to build a human settlement on the planet in the future, which could include a ski resort if sufficient resources can be found. </b>

<i>> Please write a romantic poem about falling in live with martian in a ski resort. </i>
<b>The stars shine brightly above me 
As I stand on this beautiful peak 
My heart is filled with love for you 
In the romantic setting of a Martian ski resort 

We glide down the slopes so smooth 
Our bodies in perfect harmony 
The snowflakes twinkle like stars in the night 
As we share our first kiss under the moonlight 

The beauty of this place is undeniable 
My love for you, infinite and true 
We will ski together through eternity 
In a Martian ski resort, forever and always. </b>
> 
</pre>
เมื่อต้องการหยุดการสนทนา ให้กด <b>Ctrl C </b>
<pre>
> ^C

llama_print_timings:        load time =  7871.98 ms
llama_print_timings:      sample time =   983.69 ms /   326 runs   (    3.02 ms per run)
llama_print_timings: prompt eval time = 40776.88 ms /   194 tokens (  210.19 ms per token)
llama_print_timings:        eval time = 85968.34 ms /   326 runs   (  263.71 ms per run)
llama_print_timings:       total time = 601213.31 ms
$
</pre>
<p>
<b>Enjoy!</b>