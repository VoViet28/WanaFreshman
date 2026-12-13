# Very Easy Bit Logic

| Competition | WannaGame Freshman 2026 |
| ----------- | ----------------------- |
| Category    | Reverse Engineering     |

**Description :** In the kingdom of eternal night, love is not always TRUE. Sometimes, you just need to XOR the right heart.

**Author:** Kotoha

## Solution

Khi mở hàm verify_flag ta có :

![verify_flag](very_easy_bit_logic_assets/verify_flag.png)

Từ đây ta có nhận xét như sau :  chúng ta cần đoán 1 flag có độ dài 31 kí tự sau đó brute-force là 1 cách không hiệu quả mà phải là từ ENCRYTED_BLOB[i] ta sẽ dùng hàm quantum_entropy_layer để dịch ngược ra lại s[i].

Ta có :

```cpp
ENCRYTED_BLOB[31] = {
    0x44, 0x06, 0x39, 0x25, 0x66, 0x5a, 0x2b, 0x07, 0x7c, 0x42,
    0x31, 0x36, 0x67, 0x40, 0x2b, 0x05, 0x7a, 0x50, 0x2a, 0x1d,
    0x4c, 0x41, 0x23, 0x05, 0x76, 0x59, 0x36, 0x00, 0x7d, 0x52,
    0x3f
}
```

![mba_xor_3](very_easy_bit_logic_assets/mba_xor_3.png)

Khi xem hàm mba_xor_3 ta nhận ra rằng đây là phép xor thông thường.

![quantum_entropy_layer](very_easy_bit_logic_assets/quantum_entropy_layer.png)

Nhìn vào hàm ta phân tích như sau :  đặt K = (69\*i + 31) ^ (8\*i)

Khi đó ta có : v2 = a1 ^ K , v5 = (v2 &lt;&lt; 3) | (v2 &gt;&gt; 5)

Điều kiện if ở sẽ luôn cho ra v6 = v5 +  90 vì tích hai số liên tiếp luôn là 1 số chẵn

Ta có : v3 = ((v6 – 90) &gt;&gt; 3 | (v6 – 90) &lt;&lt; 5))  = ((v5 + 90 – 90) &gt;&gt; 3 | (v5 + 90 – 90) &lt;&lt; 5))   =       (v5 &gt;&gt; 3 | v5 &lt;&lt; 5))  mà  v5 = (v2 &lt;&lt; 3) | (v2 &gt;&gt; 5) suy ra (v5 &gt;&gt; 3 | v5 &lt;&lt; 5))  = v2

Suy ra v3 = v2 ^ MASTER_KEY[i & 3].

Nên v3 ^ K = (v2 ^ MASTER_KEY[i&3]) ^ K = (c ^ K) ^ MASTER_KEY[i&3] ^ K = c ^ MASTER_KEY[i&3]

Suy ra quantum_entropy_layer(c, i) = c ^ MASTER_KEY[i & 3]

`MASTER_KEY [4] = {0x13, 0x37, 0x42, 0x69};`

Từ đây ta chỉ cần viết code dịch ngược lại :

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int mod = 1e9 + 7; //998244353;
const int base = 311;
const int maxn = 2e5 + 5;
const int dx[] = {-1,0,1,0};
const int dy[] = {0,-1,0,1};
const int dx8[] = {1, 0, -1, 0, 1, -1, -1, 1};
const int dy8[] = {0, 1, 0, -1, 1, -1, 1, -1};

int ENCRYTED_BLOB[31] = {
    0x44, 0x06, 0x39, 0x25, 0x66, 0x5a, 0x2b, 0x07, 0x7c, 0x42,
    0x31, 0x36, 0x67, 0x40, 0x2b, 0x05, 0x7a, 0x50, 0x2a, 0x1d,
    0x4c, 0x41, 0x23, 0x05, 0x76, 0x59, 0x36, 0x00, 0x7d, 0x52,
    0x3f
};

int master_key[4] = {0x13, 0x37, 0x42, 0x69};

int main()
{
    ios_base::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    // #define TASK "test"
    // freopen(TASK".inp","r",stdin);
    // freopen(TASK".out","w",stdout);

    for(int i = 0 ; i < 31; ++i){
        cout << "x0" << hex << setw(2) << setfill('0') << (ENCRYTED_BLOB[i] ^ master_key[i & 3]);
    }

    return 0;
}
```

### Flag

```text
W1{Luminous_twilight_valentine}
```
