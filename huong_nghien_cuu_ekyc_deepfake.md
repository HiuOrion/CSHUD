# Dinh huong nghien cuu: Bao mat da lop chong Deepfake trong eKYC

Ngay lap: 2026-04-25  
De tai goc: "Nghien cuu co che bao mat da lop chong lai tan cong gia mao danh tinh bang Deepfake trong cac quy trinh xac thuc dinh danh dien tu (eKYC)"

## 1. Ket luan brainstorming

Huong di nen chon:

> Xay dung va danh gia mot co che bao mat da lop cho eKYC, ket hop kiem chung nguon thu nhan du lieu, Presentation Attack Detection (PAD), Injection Attack Detection (IAD), doi chieu giay to/tai khoan dinh danh, phan tich rui ro phien giao dich va quy trinh xu ly ngoai le, nham giam nguy co gia mao danh tinh bang deepfake trong buoc dinh danh va tai xac thuc.

Khong nen di theo huong "chi xay mot deepfake detector". Huong do de bi loi thoi, kho bao ve ve mat an toan thong tin, va khong bao quat duoc tan cong injection qua virtual camera, emulator, hook API, video stream bi thay the, hoac giay to tuy than bi gia mao.

Ten de tai nen tinh chinh:

> "Mo hinh bao mat da lop dua tren PAD/IAD, xac thuc thiet bi va cham diem rui ro nham chong gia mao danh tinh bang deepfake trong quy trinh eKYC"

Neu can ten hoc thuat hon:

> "A Multi-layer Identity Proofing Security Framework Against Deepfake-enabled Impersonation in eKYC"

## 2. Ly do de tai co gia tri

eKYC hien nay thuong dua vao anh giay to tuy than, selfie/video selfie, so khop khuon mat va liveness. Deepfake lam suy yeu gia dinh "nguoi trong video la nguoi dang co mat that". NIST SP 800-63A-4 da neu ro nhieu tan cong moi ket hop digital injection voi cong cu AI sinh de tao/sua anh, video cua nguoi dung va giay to, nham qua mat kiem tra tai lieu, sinh trac hoc va so sanh truc quan.

ENISA cung tach ro cac nhom tan cong trong remote identity proofing: presentation attack vao khuon mat, injection attack vao du lieu sinh trac, va tan cong vao giay to tuy than. Bao ve hieu qua vi the phai la phong thu theo lop, co do luong, co quy trinh xu ly rui ro, co yeu cau rieng tu va kha dung.

O Viet Nam, boi canh rat phu hop: Nghi dinh 69/2024/ND-CP ve dinh danh va xac thuc dien tu co hieu luc tu 01/07/2024; NHNN da ap dung yeu cau xac thuc sinh trac hoc cho nhieu giao dich truc tuyen theo Quyet dinh 2345/QD-NHNN tu 01/07/2024; khung bao ve du lieu ca nhan tiep tuc duoc tang cuong voi Nghi dinh 356/2025/ND-CP co hieu luc tu 01/01/2026. Sinh trac hoc la du lieu nhay cam, nen de tai phai gan voi bao mat, quyen rieng tu va trach nhiem giai trinh.

## 3. Pham vi nen giu

Tap trung:

- eKYC tu xa qua mobile/web, uu tien mobile app vi co the bo sung device attestation, app integrity va NFC doc CCCD/ho chieu neu co.
- Sinh trac khuon mat, vi day la luong eKYC pho bien nhat va gan truc tiep voi deepfake.
- Hai pha: dang ky/onboarding va tai xac thuc/re-binding khi giao dich rui ro cao.
- Tan cong deepfake lien quan den khuon mat: face swap, face reenactment, prerecorded video, virtual camera, emulator, stream injection.
- Ket hop voi giay to tuy than/dinh danh dien tu, nhung khong bien de tai thanh OCR/document forensics don thuan.

Khong nen mo rong qua som:

- Khong nghien cuu tat ca sinh trac hoc nhu giong noi, van tay, mong mat trong cung mot lan.
- Khong tu xay toan bo he thong eKYC thuong mai.
- Khong phat trien cong cu tan cong deepfake hoan chinh; chi dung bo mau hop phap, mo phong phong thi nghiem va video duoc phep.
- Khong dua ra ket luan phap ly thay cho tu van phap che; chi dung quy dinh lam rang buoc thiet ke.

## 4. Cau hoi nghien cuu

RQ1. Nhung duong tan cong deepfake nao co kha nang qua mat quy trinh eKYC pho bien?

- Presentation attack: in anh, phat video tren man hinh, mask/3D mask, deepfake video hien thi truoc camera.
- Injection attack: virtual camera, emulator, hook Camera API/WebRTC, thay stream truoc khi server xu ly.
- Document attack: anh/scan giay to bi sua, video giay to bi thao tung, su dung anh chan dung tren giay to that cua nan nhan.
- Session fraud: bot automation, lap nhieu lan thu, thay doi thiet bi/IP, social engineering nguoi that thuc hien ho.

RQ2. Nhung lop phong thu nao co tac dung bo sung nhau, va lop nao nen bat buoc o muc rui ro cao?

RQ3. Co the hop nhat tin hieu PAD, IAD, device trust, document trust va fraud signals thanh mot risk score minh bach khong?

RQ4. Co che de xuat giam ty le chap nhan tan cong den muc nao, doi lai False Reject Rate, thoi gian xu ly va trai nghiem nguoi dung ra sao?

RQ5. He thong can thiet ke the nao de tuan thu bao ve du lieu sinh trac hoc: dong y, toi thieu hoa du lieu, ma hoa, luu vet, xoa/luu tru co thoi han, giai trinh?

## 5. Mo hinh bao mat da lop de xuat

### Lop 0: Quan tri, phap ly va rieng tu

Muc tieu: tranh thiet ke mot he thong "bat duoc deepfake nhung vi pham quyen rieng tu".

Thanh phan:

- Thong bao ro muc dich thu thap sinh trac hoc va co che dong y.
- Toi thieu hoa du lieu: chi luu dac trung/template hoac bang chung can thiet, han che luu raw video neu khong bat buoc.
- Ma hoa du lieu khi truyen va khi luu.
- Phan quyen truy cap bang chung sinh trac hoc.
- Log/audit day du de truy vet quyet dinh chap nhan/tu choi.
- Co kenh khieu nai, review thu cong va giai quyet false reject.

### Lop 1: Kiem tra moi truong va thiet bi dau cuoi

Muc tieu: tang do tin cay rang mau anh/video den tu camera that trong phien eKYC.

Tin hieu nen thu:

- Device fingerprint, OS/app version, root/jailbreak, emulator, debug/hook framework.
- App integrity: Play Integrity API, Apple App Attest/DeviceCheck neu trien khai mobile.
- Kiem tra virtual camera, WebRTC tampering, permission anomaly.
- Ket noi TLS, certificate pinning, session binding, replay protection.
- Nonce phien va timestamp gan voi tung mau video/anh.

Gia tri nghien cuu: day la lop quan trong de chong injection, thuong bi bo qua neu chi lam AI detector.

### Lop 2: Kiem tra giay to va nguon du lieu dinh danh

Muc tieu: dam bao danh tinh goc khong bi dung bang giay to gia/anh gia.

Thanh phan:

- OCR va kiem tra logic truong du lieu.
- Doc MRZ/barcode/NFC neu giay to ho tro.
- So khop anh chan dung tren giay to voi selfie/video.
- Doi chieu voi nguon tin cay neu co: VNeID, CSDL dan cu, he thong xac thuc dien tu, danh sach giay to het han/bi bao mat.
- Phat hien anh giay to bi sua, anh chup man hinh, moire, glare, template bat thuong.

Chu y: neu khong co NFC hoac nguon doi chieu chinh thong, phai tang trong so cac lop khac va dua vao review thu cong voi giao dich rui ro cao.

### Lop 3: PAD/liveness chong presentation attack

Muc tieu: phan biet nguoi that truoc camera voi anh/video/mask duoc trinh bay truoc camera.

Thanh phan:

- Passive liveness: texture, depth cue, motion consistency, reflection, moire/display artifact.
- Active liveness: quay dau, nhin theo diem, cuoi, doc chuoi, blink, thay doi goc mat.
- Challenge-response ngau nhien, ngan, co entropy cao, khong de chuan bi truoc.
- Ket hop active va passive PAD, khong chi dung blink/head-turn vi deepfake co the mo phong.

Chi so danh gia nen dung:

- APCER/BPCER theo ISO/IEC 30107-3.
- IAPAR theo FIDO Biometrics Requirements.
- FRR/FAR va Failure-to-Acquire de do tac dong toi nguoi dung that.

### Lop 4: IAD chong injection attack

Muc tieu: phat hien viec thay the mau sinh trac sau camera, truoc khi feature extraction/so khop.

Thanh phan:

- Phat hien virtual camera/emulator/hook.
- Rang buoc challenge-response voi stream live: visual nonce, mau sac ngau nhien phan xa len mat, cau doc ngau nhien, thay doi anh sang/overlay.
- Kiem tra tinh lien tuc thoi gian: frame timestamp, jitter bat thuong, encoding artifact, metadata mismatch.
- Ky/gan hash cho cac frame/chunk quan trong voi nonce phien.
- Phan tich dau vet deepfake/generative AI nhu mot signal, khong phai signal duy nhat.

Nen tham chieu CEN/TS 18099:2024 ve Biometric Data Injection Attack Detection, vi ISO/IEC 30107 chu yeu danh cho presentation attack tai sensor va khong bao phu het injection.

### Lop 5: So khop sinh trac va phat hien deepfake theo ngu canh eKYC

Muc tieu: xac minh video/selfie co cung nguoi voi anh tham chieu va co dau hieu bi thao tung hay khong.

Huong ky thuat kha thi:

- Face embedding consistency theo thoi gian: vector danh tinh khong nen dao dong bat thuong giua cac frame.
- So sanh voi anh dang ky/anh tren giay to: phat hien identity discrepancy.
- Temporal artifact detection: bien dang mieng/mat, edge blending, lighting inconsistency, landmark instability.
- Ensemble nhe: ket hop model face recognition, model artifact, model temporal.
- Calibration theo nguong rui ro: nguong khac nhau cho onboarding, tai xac thuc giao dich lon, khoi phuc tai khoan.

Quan diem bao ve: deepfake detector chi la mot lop tin hieu trong risk engine, khong duoc dung lam "cong tac dong/mo" duy nhat.

### Lop 6: Risk engine va quyet dinh da muc

Muc tieu: khong bien he thong thanh binary "pass/fail" don gian.

Tin hieu dau vao:

- PAD score.
- IAD score.
- Face match score.
- Document trust score.
- Device/app integrity score.
- Network/IP/geolocation anomaly.
- Tan suat thu lai, hanh vi thao tac, thoi gian hoan thanh.
- Lich su tai khoan, SIM/device change, giao dich lien quan toi fraud list neu co.

Quyet dinh dau ra:

- Accept: rui ro thap, cac lop chinh deu dat.
- Step-up: yeu cau NFC, VNeID, FIDO/passkey, OTP nang cao, hoac live agent.
- Manual review: diem mau thuan, nghi ngo gia mao nhung chua du bang chung.
- Reject/lock/hold: co dau hieu injection, deepfake ro, giay to khong hop le, thiet bi bi can thiep.

### Lop 7: Giam sat sau eKYC

Muc tieu: eKYC khong ket thuc tai luc mo tai khoan.

Thanh phan:

- Notice of proofing: thong bao cho chu the sau khi dinh danh thanh cong.
- Phat hien bat thuong sau onboarding: nap/rut/chuyen tien, doi thiet bi, doi thong tin, tai khoan nhan tien nghi gian lan.
- Tai xac thuc theo rui ro: sinh trac + FIDO/passkey/chung thu so voi giao dich gia tri cao.
- Redress: co duong xu ly khi nguoi dung bi tu choi sai hoac bi mao danh.

## 6. Dong gop khoa hoc nen nham toi

Dong gop 1: Taxonomy tan cong deepfake trong eKYC bang tieng Viet, tach ro presentation attack, injection attack, document attack va session fraud.

Dong gop 2: Kien truc bao mat da lop co mapping voi chuan quoc te: NIST SP 800-63A-4, ISO/IEC 30107-3, ISO/IEC 19795, FIDO Biometrics, FIDO DocAuth, ENISA RIDP Good Practices, CEN/TS 18099.

Dong gop 3: Risk scoring/fusion model cho eKYC, trong do moi lop phong thu tao mot signal co trong so va co nguong ra quyet dinh.

Dong gop 4: Bo kich ban thuc nghiem va chi so danh gia co the lap lai:

- Baseline eKYC: document + face match + liveness co ban.
- De xuat: baseline + device/app trust + active/passive PAD + IAD challenge + risk engine.
- So sanh attack success rate, false reject, thoi gian xu ly, so ca can manual review.

Dong gop 5: Khuyen nghi trien khai trong boi canh Viet Nam: CCCD gan chip/NFC, VNeID, quy dinh NHNN, bao ve du lieu sinh trac hoc.

## 7. Thiet ke thuc nghiem kha thi

### Dataset va mau thuc nghiem

Neu khong co du lieu that cua ngan hang, co the dung:

- Video nguoi that tu tinh nguyen vien co dong y.
- Anh giay to gia lap/anonymized, khong dung CCCD that neu khong co phe duyet dao duc.
- Dataset cong khai ve face anti-spoofing/deepfake neu license cho phep.
- Video deepfake tu dataset cong khai hoac tu mau tong hop noi bo voi nguoi tham gia dong y.
- Kich ban injection mo phong bang virtual camera trong lab, khong phat hanh huong dan tan cong chi tiet.

Can co phieu dong y va quy trinh xoa du lieu sau thuc nghiem.

### Kich ban tan cong

Muc A - co ban:

- Anh in.
- Anh hien tren man hinh dien thoai.
- Video replay tren man hinh.

Muc B - trung binh:

- Video deepfake da tao truoc.
- Video reenactment doc cau lenh don gian.
- Virtual camera dua video co san vao luong web.

Muc C - nang cao:

- Real-time face swap co do tre thap.
- Emulator/rooted device/hook camera pipeline.
- Ket hop giay to that cua nan nhan + deepfake video.

### Cac cau hinh he thong can so sanh

S0. Baseline:

- OCR/document check co ban.
- Face match.
- Mot liveness challenge co ban.

S1. PAD nang cao:

- Passive + active liveness.
- Challenge ngau nhien.

S2. IAD/device trust:

- S1 + phat hien emulator/virtual camera/root/hook.
- Nonce phien va metadata/frame consistency.

S3. Risk engine day du:

- S2 + document trust + network/device anomaly + transaction risk + manual review threshold.

### Chi so danh gia

Bao mat:

- Attack Success Rate (ASR).
- APCER/BPCER theo ISO/IEC 30107-3.
- IAPAR theo FIDO.
- Ti le phat hien injection thanh cong.
- Ti le replay/virtual camera bi chan.

Van hanh:

- False Reject Rate (FRR).
- False Accept Rate (FAR).
- Failure-to-Acquire.
- Thoi gian trung binh hoan thanh eKYC.
- Ti le can manual review.

Cong bang va kha dung:

- Sai khac FRR theo nhom tuoi, gioi tinh, tone da neu co du mau va dong y.
- Tac dong voi nguoi deo kinh, anh sang yeu, camera thap, nguoi khuyet tat.

Rieng tu:

- So loai du lieu sinh trac hoc duoc luu.
- Thoi gian luu.
- Co/khong co ma hoa, access control, audit log.
- Co/khong co co che xoa va khieu nai.

## 8. Cau truc de cuong/de an thac si de xuat

Chuong 1. Tong quan va dat van de

- eKYC va remote identity proofing.
- Deepfake trong gia mao danh tinh.
- Boi canh Viet Nam va ly do can bao mat da lop.
- Muc tieu, cau hoi nghien cuu, pham vi.

Chuong 2. Co so ly thuyet va chuan lien quan

- Biometric verification, face recognition, liveness/PAD.
- Presentation attack vs injection attack.
- Deepfake generation va cac dau vet phat hien.
- NIST SP 800-63A-4, ISO/IEC 30107, ISO/IEC 19795, FIDO, ENISA, CEN/TS 18099.
- Yeu cau bao ve du lieu sinh trac hoc.

Chuong 3. Mo hinh de xuat

- Threat model.
- Kien truc 7 lop.
- Risk engine va quy tac ra quyet dinh.
- Quy trinh onboarding, step-up, manual review, redress.

Chuong 4. Cai dat/Proof of Concept

- Luong mobile/web demo.
- Module document check gia lap.
- Module face match.
- Module PAD/IAD.
- Risk score service.
- Logging va privacy controls.

Chuong 5. Thuc nghiem va danh gia

- Dataset.
- Kich ban tan cong.
- Baseline vs mo hinh de xuat.
- Chi so bao mat, van hanh, cong bang, rieng tu.
- Phan tich trade-off.

Chuong 6. Ket luan va huong phat trien

- Tong ket dong gop.
- Gioi han.
- Huong phat trien: C2PA/provenance, verifiable credentials, passkeys/FIDO2, trusted camera pipeline, federation voi VNeID.

## 9. San pham nen tao trong qua trinh lam

- `01_literature_review.md`: tong hop tai lieu va chuan.
- `02_threat_model.md`: mo hinh tan cong, tai san can bao ve, trust boundaries.
- `03_architecture.md`: kien truc da lop va data flow.
- `04_experiment_plan.md`: dataset, kich ban, metrics.
- `05_privacy_compliance.md`: dong y, luu tru, ma hoa, xoa du lieu, quyen chu the du lieu.
- Proof of Concept: demo risk scoring voi dau vao gia lap hoac video test hop phap.
- Bang mapping lop bao ve -> tan cong -> metrics -> chuan tham chieu.

## 10. Rui ro lech huong can tranh

- Sa vao huan luyen deepfake detector nhu mot bai computer vision don thuan.
- Tap trung qua nhieu vao UI eKYC ma bo qua threat model.
- Trinh bay "AI phat hien deepfake" nhu cau tra loi duy nhat.
- Dung du lieu CCCD/sinh trac hoc that ma khong co dong y va ke hoach bao ve.
- Bo qua injection attack, trong khi day la duong tan cong nguy hiem hon presentation attack truyen thong.
- Khong do false reject va usability, dan den mo hinh an toan tren giay nhung kho dung.
- Khong gan voi chuan, dan den kho bao ve tinh khoa hoc/ung dung.

## 11. Roadmap 12 thang

Thang 1-2:

- Doc tai lieu nen.
- Chot threat model.
- Lap bang mapping chuan va quy dinh.

Thang 3-4:

- Thiet ke kien truc da lop.
- Chon metrics va kich ban thuc nghiem.
- Xin/tao dataset hop phap.

Thang 5-7:

- Xay PoC baseline va cac module can thiet.
- Cai dat risk engine phien ban dau.

Thang 8-9:

- Chay thuc nghiem baseline vs de xuat.
- Tinh metrics, phan tich trade-off.

Thang 10:

- Viet chuong mo hinh, thuc nghiem, ket qua.
- Bo sung phan privacy/compliance.

Thang 11:

- Ra soat khoa hoc, chuan hoa trich dan.
- Chuan bi slide bao ve.

Thang 12:

- Chay lai thuc nghiem neu can.
- Dong goi ma nguon/demo, bang ket qua, phu luc.

## 12. Nguon can bam sat

Chuan va huong dan quoc te:

- NIST SP 800-63-4 Digital Identity Guidelines: https://pages.nist.gov/800-63-4/sp800-63.html
- NIST SP 800-63A-4 Identity Proofing and Enrollment: https://pages.nist.gov/800-63-4/sp800-63a.html
- ENISA Remote ID Proofing Good Practices, March 2024: https://www.enisa.europa.eu/publications/remote-id-proofing-good-practices
- ISO/IEC 30107-3:2023 PAD testing and reporting: https://www.iso.org/standard/79520.html
- ISO/IEC 19795-1:2021 biometric performance testing: https://www.iso.org/standard/73515.html
- ISO/IEC 19795-10:2024 demographic performance variation: https://www.iso.org/standard/81223.html
- FIDO Biometrics Requirements v4.0, May 2024: https://fidoalliance.org/specs/biometric/requirements/Biometrics-Requirements-v4.0-fd-20240522.html
- FIDO Document Authenticity Verification Requirements v1.1, July 2024: https://fidoalliance.org/specs/idv/docauth/document-authenticity-verification-requirements-v1.1-fd-20240709.html
- CEN/TS 18099:2024 Biometric Data Injection Attack Detection: https://standards.iteh.ai/catalog/standards/cen/43336798-87a4-49d1-9a0b-4e74c73345a7/cen-ts-18099-2024
- W3C Verifiable Credentials 2.0, May 2025: https://www.w3.org/press-releases/2025/verifiable-credentials-2-0/

Tai lieu nghien cuu:

- "Seeing is Living? Rethinking the Security of Facial Liveness Verification in the Deepfake Era", USENIX Security 2022: https://www.usenix.org/conference/usenixsecurity22/presentation/li-changjiang
- "GOTCHA: Real-Time Video Deepfake Detection via Challenge-Response", IEEE Euro S&P 2024: https://arxiv.org/abs/2210.06186
- "Robust Deepfake Detection for Electronic Know Your Customer Systems Using Registered Images", FG 2025: https://arxiv.org/abs/2507.22601

Boi canh Viet Nam:

- Nghi dinh 69/2024/ND-CP ve dinh danh va xac thuc dien tu, hieu luc 01/07/2024: https://vanban.chinhphu.vn/?docid=210491&pageid=27160
- NHNN ve xac thuc sinh trac hoc, Quyet dinh 2345 va cac quy dinh lien quan: https://www.sbv.gov.vn/vi/web/sbv_portal/w/sbv619010
- Nghi dinh 13/2023/ND-CP ve bao ve du lieu ca nhan, hieu luc 01/07/2023: https://vanban.chinhphu.vn/?classid=1&docid=207759&pageid=27160&typegroupid=4
- Nghi dinh 356/2025/ND-CP huong dan Luat Bao ve du lieu ca nhan, hieu luc 01/01/2026: https://vanban.chinhphu.vn/?classid=0&docid=216387&pageid=27160

## 13. Cau nhac nho de giu dung huong

Neu mot noi dung khong tra loi duoc it nhat mot trong cac cau hoi sau, nen cat hoac dua vao phu luc:

- No nam o lop phong thu nao trong mo hinh?
- No chong duong tan cong nao trong threat model?
- No duoc do bang metric nao?
- No lien quan den chuan/quy dinh nao?
- No co anh huong gi den rieng tu, false reject hoac trai nghiem nguoi dung?

Muc tieu cuoi cung khong phai la "phat hien deepfake tot nhat", ma la "tang muc dam bao danh tinh trong eKYC bang co che phong thu da lop, co the do luong, giai thich va trien khai duoc".
