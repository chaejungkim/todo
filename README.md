flowchart TD
    R1["R1 (Router / DHCP Server)<br/>Sub-ifs: .10, .20, .99<br/>STAFF_POOL / ENG_POOL"]
    DSW["Dist-SW1 (Distribution Switch)<br/>STP Root Bridge + Root Guard<br/>DHCP Snooping"]
    ASW1["Access-SW1 (Access Switch 1)<br/>VLAN 10 (10.10.10.0/24)"]
    ASW2["Access-SW2 (Access Switch 2)<br/>VLAN 20 (10.10.20.0/24)"]
    PC1["PC1 (Staff)<br/>VLAN 10 | Untrusted"]
    ROGUE["Rogue-PC<br/>VLAN 10 | Untrusted & Rate Limit"]
    PC2["PC2 (Engineering)<br/>VLAN 20 | Untrusted"]

    R1 ---|"802.1Q Trunk (VLAN 10, 20, 99)<br/>Native VLAN 99 - DHCP Trusted"| DSW
    DSW ---|"802.1Q Trunk (VLAN 10, 20, 99)<br/>Native VLAN 99 - Root Guard"| ASW1
    DSW ---|"802.1Q Trunk (VLAN 10, 20, 99)<br/>Native VLAN 99 - Root Guard"| ASW2
    ASW1 ---|"Access VLAN 10"| PC1
    ASW1 ---|"Access VLAN 10"| ROGUE
    ASW2 ---|"Access VLAN 20"| PC2
```[cite: 1]

*(참고: GitHub Mermaid에서 화살표 라벨 안에 `|` 문자가 들어가면 문법이 꼬일 수 있어서 위쪽은 `-`로 깔끔하게 정리했어요.)*

---

### 2. GitHub용 ASCII 박스 (선 안 깨지게 수정한 버전)

```text
+---------------------------------------------------------+
|               R1 (Router / DHCP Server)                 |
|  Subinterfaces: .10 (Staff), .20 (Eng), .99 (Native)    |
|  DHCP Pools: STAFF_POOL (10.10.10.0/24)                 |
|              ENG_POOL   (10.10.20.0/24)                 |
+----------------------------+----------------------------+
                             | 802.1Q Trunk (VLAN 10, 20, 99)
                             | Native VLAN 99 | DHCP Snooping Trust
+----------------------------v----------------------------+
|             Dist-SW1 (Distribution Switch)              |
|  STP Root Bridge (VLAN 10, 20) + STP Root Guard         |
|  DHCP Snooping Enabled (VLAN 10, 20)                    |
+--------------+------------------------------+-----------+
               | Trunk (10,20,99)             | Trunk (10,20,99)
               | Native 99, Root Guard        | Native 99, Root Guard
+--------------v--------------+    +----------v------------+
|    Access-SW1 (Access 1)    |    |   Access-SW2 (Access 2)|
|    VLAN 10 (10.10.10.0/24)  |    |   VLAN 20 (10.10.20.0/24)|
+--------+-----------+--------+    +-----------+-----------+
         | Access    | Access                  | Access
         | VLAN 10   | VLAN 10                 | VLAN 20
+--------v---+   +---v-----------+       +-------v-------+
|    PC1     |   |   Rogue-PC    |       |      PC2      |
|  (Staff)   |   | (Untrusted /  |       |     (Eng)     |
| Untrusted  |   |  Rate Limit)  |       |   Untrusted   |
+------------+   +---------------+       +---------------+
```[cite: 1]

---

**LinkedIn에 올릴 거라면** GitHub 화면에서 Mermaid 다이어그램이 예쁘게 그려진 부분을 `Command + Shift + 4`로 캡처해서 LinkedIn 이미지로 올리시는 게 제일 깔끔합니다[cite: 1, 2]. (지금 열려 있는 `todo` 레포지토리는 원래 쓰시던 다른 용도 레포지토리 같은데, 다이어그램 캡처용으로만 잠깐 미리보기 보시는 거면 캡처 후 원래대로 돌려두시면 됩니다[cite: 2]!)
