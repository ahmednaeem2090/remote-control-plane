This project is a ESP32-C3 powered RC plane. It is focused purely on flight control and motor driving. It controls dual motors, processes basic flight logic. 

The system provides:

Motor control Basic stabilization logic Battery-powered operation

Future upgrades can include cameras, Auto pilot, etc.

Why I made it:

I've always seen that rc plane are very expensive. I personally wanted to make something easy, cheap so anyone can copy it. I've always been fascinated by planes and i'd love a chance to make one!

How to use it:

Hardware setup Connect ESP32-C3 to motor drivers Attach LiPo battery Upload firmware Flash firmware using Arduino IDE Select ESP32-C3 board Power on Connect battery System initializes motors and begins control loop.



Here is a screenshot of a 3d model:<img width="552" height="524" alt="image" src="https://github.com/user-attachments/assets/915759fc-d273-4a0e-8ed0-c527c2a59f1c" />
and the screenshot of the components<img width="1602" height="1079" alt="image" src="https://github.com/user-attachments/assets/736d70b3-7b92-4f27-b627-2fda818ad353" /> but instead of custom made motor drivers i 
will be usig tb6612 which is more stable and safer and also cheaper becuase you have to buy smaller items in bulk.



