# John the Ripper
# RSA
暗号のつくりかた(かんたんなせつめい)  
```
    N: N = p * q (pとqはともに素数)  
    L: L = LCM(p - 1, q - 1)  
    E: 1 < E < L かつ gcd(E, L) = 1  
    D: 1 < D < L かつ E * D mod L = 1  
  としたとき，平分mは，次のようにして暗号cにできる
    c = m ^ E mod N  
    m = c ^ D mod N  
  この時
    公開鍵: (E, N)
    プライベート鍵: (D, N)
  ただし，mはNよりも小さくなければならない
```
