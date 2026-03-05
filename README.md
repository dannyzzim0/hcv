# hcv
hcv positive
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>경상남도 C형간염 치료연계 조사</title>
<style>
body { font-family: sans-serif; padding:20px; max-width:800px; margin:auto; }
h3 { margin-top:30px; }
.question { margin-bottom:20px; }
button { padding:12px; width:100%; margin-top:20px; font-size:16px; }
.hidden { display:none; }
</style>
</head>
<body>

<h2>경상남도 C형간염 치료연계 설문조사</h2>
<p>본 조사는 치료연계 및 정책 수립을 위한 목적으로만 사용됩니다.</p>

<form id="surveyForm">

<h3>1. 일반적 특성</h3>

<div class="question">
1. 성별<br>
<label><input type="radio" name="gender" value="남성"> 남성</label><br>
<label><input type="radio" name="gender" value="여성"> 여성</label>
</div>

<div class="question">
2. 연령<br>
<input type="number" name="age" required> 세
</div>

<div class="question">
3. 확진 당시 증상 여부<br>
<label><input type="radio" name="symptom" value="있음"> 증상 있었음</label><br>
<label><input type="radio" name="symptom" value="없음"> 증상 없었음</label>
</div>

<div class="question">
4. 진단 경위<br>
<label><input type="radio" name="diagnosis" value="건강검진"> 건강검진</label><br>
<label><input type="radio" name="diagnosis" value="증상검사"> 증상검사</label><br>
<label><input type="radio" name="diagnosis" value="우연발견"> 우연발견</label><br>
<label><input type="radio" name="diagnosis" value="기타"> 기타</label>
</div>

<h3>2. 치료 이행 여부</h3>

<div class="question">
5. 확진 이후 치료 여부<br>
<label><input type="radio" name="treatment_status" value="완료"> 치료완료</label><br>
<label><input type="radio" name="treatment_status" value="치료중"> 현재 치료중</label><br>
<label><input type="radio" name="treatment_status" value="미치료"> 치료받은 적 없음</label><br>
<label><input type="radio" name="treatment_status" value="중단"> 치료중단</label>
</div>

<div class="question hidden" id="noTreatmentReason">
6. 치료를 받지 않은 이유 (중복선택)<br>
<label><input type="checkbox" name="no_reason" value="무증상"> 증상이 없어서 필요성 못 느낌</label><br>
<label><input type="checkbox" name="no_reason" value="권유없음"> 의사 권유 없음</label><br>
<label><input type="checkbox" name="no_reason" value="비용"> 병원비 부담</label><br>
<label><input type="checkbox" name="no_reason" value="접근성"> 병원 접근 불편</label><br>
<label><input type="checkbox" name="no_reason" value="시간"> 시간 문제</label><br>
<label><input type="checkbox" name="no_reason" value="완치모름"> 완치 가능 여부 몰랐음</label><br>
<label><input type="checkbox" name="no_reason" value="부작용"> 부작용 걱정</label><br>
<label><input type="checkbox" name="no_reason" value="기타"> 기타</label>
</div>

<h3>3. 치료 인식 및 의향</h3>

<div class="question">
7. C형간염은 완치 가능 질환임을 알고 있었습니까?<br>
<label><input type="radio" name="awareness" value="그렇다"> 그렇다</label><br>
<label><input type="radio" name="awareness" value="잘모름"> 들어봤으나 잘 모름</label><br>
<label><input type="radio" name="awareness" value="몰랐다"> 몰랐다</label>
</div>

<div class="question">
8. 현재 치료를 받을 의향이 있으십니까?<br>
<label><input type="radio" name="intention" value="있다"> 있다</label><br>
<label><input type="radio" name="intention" value="없다"> 없다</label><br>
<label><input type="radio" name="intention" value="모름"> 잘 모르겠다</label>
</div>

<div class="question hidden" id="supportQuestion">
9. 치료 의향이 있다면 필요한 지원 (중복선택)<br>
<label><input type="checkbox" name="support" value="치료비"> 치료비 지원</label><br>
<label><input type="checkbox" name="support" value="예약지원"> 진료 안내 및 예약 지원</label><br>
<label><input type="checkbox" name="support" value="기관정보"> 근처 의료기관 정보 제공</label><br>
<label><input type="checkbox" name="support" value="상담"> 치료 상담</label><br>
<label><input type="checkbox" name="support" value="기타"> 기타</label>
</div>

<h3>4. 치료연계 동의</h3>

<div class="question">
추후 치료연계 안내(경상남도감염병관리지원단 연락)에 동의하십니까?<br>
<label><input type="radio" name="consent" value="동의"> 예</label><br>
<label><input type="radio" name="consent" value="비동의"> 아니오</label>
</div>

<button type="submit">제출하기</button>

</form>

<script>
// 치료 여부에 따른 분기
document.querySelectorAll('input[name="treatment_status"]').forEach(el=>{
    el.addEventListener('change', function(){
        if(this.value === "미치료" || this.value === "중단"){
            document.getElementById("noTreatmentReason").classList.remove("hidden");
        } else {
            document.getElementById("noTreatmentReason").classList.add("hidden");
        }
    });
});

// 치료의향에 따른 분기
document.querySelectorAll('input[name="intention"]').forEach(el=>{
    el.addEventListener('change', function(){
        if(this.value === "있다"){
            document.getElementById("supportQuestion").classList.remove("hidden");
        } else {
            document.getElementById("supportQuestion").classList.add("hidden");
        }
    });
});

// 제출 이벤트
document.getElementById("surveyForm").addEventListener("submit", function(e){
    e.preventDefault();
    alert("설문이 제출되었습니다. 감사합니다.");
    this.reset();
});
</script>

</body>
</html>
