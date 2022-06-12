# 요구사항 분석
- [Link](https://miro.com/app/board/uXjVOyDROy8=/?share_link_id=950736092151)

<img width="80%" alt="image" src="https://user-images.githubusercontent.com/67811880/169971359-111ceb6a-5a64-49fc-9f8a-5dccb8cea9f1.png">
<img width="80%" alt="image" src="https://user-images.githubusercontent.com/67811880/169971662-eb01d667-7375-4c14-a499-72ba36006cf7.png">
<img width="80%" alt="Screen Shot 2022-05-24 at 4 17 07 PM" src="https://user-images.githubusercontent.com/57708971/169971865-ad1a7809-c510-4be0-b876-e7b138bd34cf.png">
<img width="80%" alt="Screen Shot 2022-05-24 at 4 17 14 PM" src="https://user-images.githubusercontent.com/57708971/169971895-012ddf19-6523-42e6-a75d-aef3375300a8.png">

---

# 도메인 모델
- [Link](https://miro.com/app/board/uXjVOyC1kZQ=/?share_link_id=302948242360)

<img width="100%" alt="image" src="https://user-images.githubusercontent.com/67811880/172293939-a3a2731e-061a-461a-a326-0d378bcbc06f.png">
<img width="100%" alt="image" src="https://user-images.githubusercontent.com/67811880/172293893-381fa3a9-6e36-49d0-924a-547c064bd2f7.png">

---

# Schema 모델

- [Link](https://drive.google.com/file/d/1Bm4MkgqyEKRRGDAbnskY26hwBY8TF7BY/view?usp=sharing)
<img width="787" alt="Screen Shot 2022-05-27 at 2 04 45 PM" src="https://user-images.githubusercontent.com/57708971/170632992-74618b38-c838-4da2-bc74-1fd4f47766c0.png">

---

# AWS Server Architecture (3계층 아키텍쳐)
<img width="800" alt="image" src="https://user-images.githubusercontent.com/67811880/171330273-f39b389a-a068-475f-8c0c-98ce2e1e1118.png">

- VPC 구성 
    - 단일 AZ, 멀티 노드 구조
    - Public Subnet
        - NAT instance, Bastion instance, EC2(WebServer)
    - Private Subnet
        - EC2(MySQL)
        - EC2(WebApplicationServer : SpringBoot)

---

# GitHub OAuth Flow

## Web Flow

![GitHubOAuthFlow 001](https://user-images.githubusercontent.com/67811880/173226369-6c1ec971-8f7b-415f-a6a8-88516d00977f.jpeg)


## Device Flow 

![GitHubOAuthFlow 002](https://user-images.githubusercontent.com/67811880/173226375-5279b6df-f2e6-4f8a-bd52-57b2bca859e6.jpeg)

