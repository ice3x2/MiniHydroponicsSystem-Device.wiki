
# 재료준비
재료는 배송비 문제로 가급적 한 곳에서 구매. 
  - **수경재배 키트**  
  - 컨트롤러 
     - NodeMCU (v1.0)
     - ATtiny85 
       - 여러 센서의 값을 읽는 역할
       - NodeMCU 와 시리얼 통신 
       - 다른 아두이노 보드로 대체 가능
  - 센서
    - TDS 센서 ([알리익스프레스](https://ko.aliexpress.com/item/33050818416.html?gatewayAdapt=glo2kor&spm=a2g0o.9042311.0.0.6d0a4c4dh8xkiu))
    - DHT21 온습도 센서 ([구입한 곳](https://www.openidea.co.kr/goods/goods_view.php?inflow=naverPay&goodsNo=1000003101&NaPm=ct%3Dkytj3v7l%7Cci%3Dcheckout%7Ctr%3Dppc%7Ctrx%3D%7Chk%3Dbb031ff8930d298d520b783e54a839a5eabe5f9e))
    - DS18B20 방수 온도 센서 ([구입한 곳](https://www.openidea.co.kr/goods/goods_view.php?inflow=naverPay&goodsNo=1000003127&NaPm=ct%3Dkytja36z%7Cci%3Dcheckout%7Ctr%3Dppc%7Ctrx%3D%7Chk%3De2ec069e750d9c5a140eeef294bf18498564d5af))
  - LED: Neopixel (ws2812) 사용 
    - 원형 45LED ([구입한 곳](https://openidea.co.kr/goods/goods_view.php?inflow=naverPay&goodsNo=1000003476&NaPm=ct%3Dkytj57ds%7Cci%3Dcheckout%7Ctr%3Dppc%7Ctrx%3D%7Chk%3Df7052eb366069a5f96354291c570b9ae0540ac86))
    - 원형 35LED ([구입한 곳](https://openidea.co.kr/goods/goods_view.php?inflow=naverPay&goodsNo=1000003475&NaPm=ct%3Dkytj5nz7%7Cci%3Dcheckout%7Ctr%3Dppc%7Ctrx%3D%7Chk%3D01de764a4e9a7aea691c6d7a2172a9c2d0852fb9))
    - 막대형 8LED x 6 ([구입한 곳](https://openidea.co.kr/goods/goods_view.php?inflow=naverPay&goodsNo=1000001256&NaPm=ct%3Dkytj5ue9%7Cci%3Dcheckout%7Ctr%3Dppc%7Ctrx%3D%7Chk%3Dbee9b10dd9850a26714f22f1dd7abb136063723c))
  - DC팬 5v 60x60x15 ([구입한 곳](https://www.openidea.co.kr/goods/goods_view.php?inflow=naverPay&goodsNo=1000009439&NaPm=ct%3Dkytj3aku%7Cci%3Dcheckout%7Ctr%3Dppc%7Ctrx%3D%7Chk%3D5316a61773aceee85637577606a238e70e2a434b))
  - 휴대용 기포기 USB용 ([구입한 곳](https://search.shopping.naver.com/catalog/25738065780?query=usb%20%EA%B8%B0%ED%8F%AC%EA%B8%B0&NaPm=ct%3Dkytj105c%7Cci%3D3ccf45cf14bfe64a2b42fb2213ede7b1c4f1100d%7Ctr%3Dslsl%7Csn%3D95694%7Chk%3Df8d1e4a374fde6e0a69ebd78a3dcae8c95b7be3d))
  - 전원
    - ~DCtoDC 컨버터 (5v 스텝다운)~
    - ~DC아답터 (12v 사용)~
    - DC아답터 (5V 4A 이상) 
  - DC모터 드라이버 (PWM) ([구입한 곳](https://www.openidea.co.kr/goods/goods_view.php?inflow=naverPay&goodsNo=1000001080&NaPm=ct%3Dkytjdd04%7Cci%3Dcheckout%7Ctr%3Dppc%7Ctrx%3D%7Chk%3D38ecc9077fb13e17abb405f85cef6ae96cc7bd06))
  - 기타 부품
    - 200~500옴 저항 => neopixel din
    - 커패시터 1000uf 이상 => neopixel 전원 
    - 세라믹 커패시터 => 기포발생 모터
    - 4.7K옴 저항 => DS18B20 의 5V 와 dout 사이에 연결
    - 푸쉬스위치 => 리셋용
    - 아답터 단자(암놈)


  





