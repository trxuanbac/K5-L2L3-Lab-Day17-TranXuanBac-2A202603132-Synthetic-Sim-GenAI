# Ảnh sinh bằng AI

Mình dùng **OpenAI ImageGen** trong ChatGPT để tạo ảnh góc nhìn dashcam ở Việt Nam.

## Số lượng ảnh

| Nhóm | Cảnh | Sinh | Giữ | Loại |
| --- | --- | ---: | ---: | ---: |
| G1 | Trẻ ló ra sau xe buýt đỗ | 7 | 4 | 3 |
| G2 | Người băng qua đường trong đêm mưa | 4 | 4 | 0 |
| G3 | Ngõ hẹp ban ngày có người và xe đỗ | 4 | 4 | 0 |
| G4 | Đường có sương mù hoặc ngược sáng | 4 | 4 | 0 |
| G5 | Phố đông giờ tan tầm | 4 | 4 | 0 |
| **Tổng** | | **23** | **20** | **3** |

Ba ảnh G1 bị loại vì trẻ đã lộ toàn thân hoặc chỉ đi cạnh xe buýt.

## Gán nhãn

Mình dùng YOLOv5s để gợi ý khung rồi rà từng ảnh, sửa khung sai và bổ sung vật bị sót. [`boxes.xml`](../ai_images/boxes.xml) có **133 box** gồm 74 `person`, 45 `car` và 14 `bus`. Có 57 box được đánh dấu `occluded` vì vật bị che.

## Lỗi thường gặp

- Khó tạo đúng cảnh trẻ vừa ló sau xe buýt.
- Mưa và ánh đèn làm ô tô ở xa mờ. Giờ tan tầm, người và xe che nhau.
- Chữ trên biển số và bảng tuyến đôi khi bị méo.

## So với CARLA

Ảnh AI bổ sung cảnh phố Việt Nam, mưa rõ hơn và có thêm tình huống người bị che. CARLA kiểm soát được góc máy và thời tiết, đồng thời có sẵn nhãn từ mô phỏng. Ảnh AI cần rà lại bằng mắt.

## Prompt đã dùng

Với dòng A hoặc B, ghép tiền tố tương ứng và phần trong bảng bằng một dấu cách. Dòng **Toàn văn** ghi đủ prompt.

**Tiền tố A**

> Create one landscape photo for a Vietnamese dashcam dataset. Realistic windshield-level perspective from a vehicle, naturally exposed documentary photo, ordinary road geometry, clear edges for detecting individuals and vehicles. No border, overlay, watermark, or montage.

**Tiền tố B**

> Photorealistic horizontal windshield-level dashcam image on a quiet Vietnamese street, in daylight. Vehicle is stationary. Single natural documentary frame without graphics. A parked, empty bus occupies the foreground.

### G1

| Ảnh | Tiền tố | Prompt hoặc phần nối tiếp |
| --- | --- | --- |
| Biến thể g1_01 đã loại | Toàn văn | Single horizontal documentary photo from a parked car's dashboard on a residential street in Hanoi. A blue city bus is parked along the curb. A fully dressed schoolchild with a backpack is walking along the sidewalk, beginning to come into view from behind the stationary bus. Quiet daytime scene with a compact parked sedan, clear street perspective and realistic details. |
| `g1_01.png` | A | On a Da Nang residential street after rain, a parked green city bus partly hides a school-age pedestrian with a blue backpack as the pedestrian walks on the sidewalk past the back of the bus. A white car is parked farther along the curb. Quiet daytime. |
| Biến thể g1_03 đã loại | A | In a quiet Hue neighborhood in the afternoon, one school-aged pedestrian wearing a light blue shirt and a backpack comes into view on the sidewalk from behind the back of a parked cream minibus. A dark compact sedan is parked in the same block. |
| Biến thể g1_04 đã loại | A | Overcast daylight on a Hai Phong residential street. A schoolchild in a red rain jacket is walking on the sidewalk and is partly visible just beyond the rear corner of a stationary teal bus at the curb. One parked silver hatchback appears ahead. |
| `g1_02.png` | B | On the left side of the image, a schoolchild on the sidewalk peeks out just past the rear corner of the bus while walking. Only the head, backpack shoulder and one arm are visible beyond the bus silhouette, with both legs safely on the sidewalk and hidden by the stationary vehicle. Green city bus, warm morning, Hanoi. |
| `g1_03.png` | B | A schoolchild with a backpack comes into view on the sidewalk immediately past the rear edge of a stationary gray and blue minibus. The bus's rear body blocks the lower body from the dashcam, while the child's head and shoulder are clearly visible. An ordinary sedan is parked up the block, narrow Hue neighborhood street. |
| `g1_04.png` | B | A stationary yellow urban minibus parked by the curb in Hanoi. A schoolchild is taking a step on the sidewalk from behind the bus. One side of the child is occluded by the bus's outer corner, only a shoulder, face, and one shoe visible. Authentic street surface and townhouses, vehicle safely stopped. |

### G2

| Ảnh | Tiền tố | Prompt hoặc phần nối tiếp |
| --- | --- | --- |
| `g2_01.png` | Toàn văn | One wide horizontal realistic dashcam photo from a stationary car in Hanoi, Vietnam. Heavy rain at night. An adult in a yellow raincoat walks across a zebra crossing in the middle distance; a silver car waits across the junction. Bright realistic headlamp reflections on wet asphalt, visible rain in the light. Natural documentary frame, no text overlays, no border. |
| `g2_02.png` | A | Night rain in Da Nang, two adults crossing from right to left, one holding an umbrella, a compact car stationary and yielding on the other side, glistening asphalt and visible rain in the street lights. |
| `g2_03.png` | A | Heavy rain at night on a residential road in Hue, an adult in a blue raincoat crosses a zebra crossing ahead, one car waits opposite, and a bus with its lights on is visible farther back. Clear reflections and rain streaks. |
| `g2_04.png` | A | A Hanoi neighborhood intersection at night in heavy rain. Two adult pedestrians occupy different points of a zebra crossing. A silver car and a city bus wait behind the line. Wide, natural dashcam perspective and realistic wet-road reflections. |

### G3

| Ảnh | Tiền tố | Prompt hoặc phần nối tiếp |
| --- | --- | --- |
| `g3_01.png` | Toàn văn | One wide horizontal documentary dashcam photograph taken from street level inside a car in a narrow Hanoi alley in daylight. Two adult pedestrians walking on opposite sides, and two ordinary compact cars parked along the curb. Realistic Vietnamese townhouses, potted plants, morning shadows. One naturally framed full photo without a border or caption. |
| `g3_02.png` | A | Narrow Ho Chi Minh City alley in daylight. Three pedestrians walking along storefront edges. A small white van and a gray hatchback are parked along the sides. Vietnamese shopfronts and balconies. |
| `g3_03.png` | A | Daytime in a narrow alley in Hue. A woman walks beside a parked red hatchback and two people approach farther away. One silver car parked near the alley opening. Close-set facades and daylight shadows. |
| `g3_04.png` | A | Midday in a tight Da Nang alley. Two people walk past a parked black compact car. Another pedestrian is approaching at a distance and a white compact car is parked against a doorway. |

### G4

| Ảnh | Tiền tố | Prompt hoặc phần nối tiếp |
| --- | --- | --- |
| `g4_01.png` | Toàn văn | A single horizontal photorealistic car dashcam frame on a highland road outside Da Lat, Vietnam. Morning fog hangs in the road; one city minibus and a white sedan are visible ahead, and one adult stands on the roadside. Realistic geometry and soft daylight, wide road-camera view. |
| `g4_02.png` | A | Vietnamese suburban road at sunrise. Strong low sun backlighting one adult pedestrian on the right shoulder and one car and one bus ahead. Realistic silhouettes with individually visible boundaries. |
| `g4_03.png` | A | Foggy morning on a tree-lined road near Sa Pa. A dark car approaches the camera, a small bus is farther away, and a single pedestrian walks on the left shoulder in mist. |
| `g4_04.png` | A | Late-afternoon backlight in Hue. The low sun is ahead and to the left. A backlit adult stands at a crosswalk edge and two cars and one minibus are visible with soft glare on the road. |

### G5

| Ảnh | Tiền tố | Prompt hoặc phần nối tiếp |
| --- | --- | --- |
| `g5_01.png` | Toàn văn | One horizontal dashcam photograph of rush hour in Ho Chi Minh City, Vietnam. View from inside a stopped car at an intersection. A city bus and several cars are waiting near a crosswalk, a few pedestrians are walking along the sidewalk, and a couple of helmeted riders sit on scooters. Candid, natural documentary realism, late afternoon light, clear visible vehicles and people. |
| `g5_02.png` | A | Hanoi rush-hour commute. A city bus and several cars queue at a traffic signal and a few people are walking near the crosswalk. A few helmeted motorcyclists are in the traffic. Soft afternoon daylight. |
| `g5_03.png` | A | Da Nang at rush hour. One city bus is merging slowly into a queue of five ordinary cars. A few pedestrians walk on the sidewalk, with a couple of motorcyclists between the lanes. Clear and believable traffic spacing. |
| `g5_04.png` | A | Ho Chi Minh City late-afternoon commute near a bus stop. A bus pulls up beside people waiting, several cars continue slowly in the adjacent lane and a couple of motorbike riders wait near the front. Moderate street-level density. |
