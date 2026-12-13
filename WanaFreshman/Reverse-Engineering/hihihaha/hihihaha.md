# hihihaha

| Competition | WannaGame Freshman 2026 |
| ----------- | ----------------------- |
| Category    | Reverse Engineering |

**Description:** hihihihi, let's laugh out loud and get free points :)

**Author:** vtnam

## Solution

Sử dụng IDA ta nhận xét rằng cần phải xử lý 3 yêu cầu để giải flag :

![main](hihihaha_assets/main.png)

### Yêu cầu 1 :

![hardCode](hihihaha_assets/hardCode.png)

Ở yêu cầu này ta thấy chỉ đúng khi s1 = “Hello WanaW1n” Suy ra đáp án cho yêu cần này là “Hello WanaW1n”. Khi giải đúng yêu cầu này ta được : W1{hihi_haha_

### Yêu cầu 2 :

![numberGroup](hihihaha_assets/numberGroup.png)

Ở yêu cầu 2 đề yêu cầu ta tìm ra chuỗi 6 số thỏa điều kiện như trên ta dễ dàng tìm được

n[0] = 7, n[1] = 25 và suy luận ra công thức :

Với i chẵn : n[i] = n[i – 1] + 2 * n[i – 2]

Với I lẻ : 3 * (n[i-1] ^ n[i-2])

→ 7 25 39 186 264 1302

Giải quyết yêu cầu 2 ta được : you_solved_it_

### Yêu cầu 3 :

![string](hihihaha_assets/string.png)

Ta có đáp án : (s[i] ^ 0x2F) – 17 = arr_u[i] ⇔ s[i] = (arr_u[i] + 17) ^ 0x2F

Có :

```cpp
arr_u[24] = {
    0x45, 0x2F, 0x49, 0x0FE, 0x33, 0x30, 0x2F, 0x47, 0x0FE, 0x36,
    0x2F, 0x47, 0x0FE, 0x4A, 0x2F, 0x0FE, 0x4C, 0x39, 0x48, 0x0FE,
    0x30, 0x2F, 0x47, 0x0FD
};
```

Ta viết code tìm s[i] như sau :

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

int arr_u[24] = {
    0x45, 0x2F, 0x49, 0x0FE, 0x33, 0x30, 0x2F, 0x47, 0x0FE, 0x36,
    0x2F, 0x47, 0x0FE, 0x4A, 0x2F, 0x0FE, 0x4C, 0x39, 0x48, 0x0FE,
    0x30, 0x2F, 0x47, 0x0FD
};

int main()
{
    ios_base::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    // #define TASK "test"
    // freopen(TASK".inp","r",stdin);
    // freopen(TASK".out","w",stdout);

        for(int i = 0 ; i < 24; ++i){
        cout << "x0" << hex << setw(2) << setfill('0') << ((arr_u[i] + 17) ^ 0x2F);
    }

    return 0;
}
```

Ta có đáp án là : you know how to rev now! => do_you_find_reverse_funny??}

### Flag

```text
W1{hihi_haha_you_solved_it_do_you_find_reverse_funny??}
```
