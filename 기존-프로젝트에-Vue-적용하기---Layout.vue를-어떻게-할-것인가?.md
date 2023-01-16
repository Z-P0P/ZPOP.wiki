
## 오늘의 이슈🤠

#  Layout.vue를 어떻게 할 것인가? 🙄
- 기존의 코드에는 main 하나에 모든 컴포넌트들이 들어있었다.
-  vue를 적용하면서 router-view와 Layout.vue가 적용됨에 따라 기존 css의 폭이 제대로 먹지않는 이슈가 발생했다. 
- 이유는 제일 상단에 먹여진 Layout.vue에서 일괄적으로 main style을 사용하고 있었기 때문이다.


<details><summary>Layout.vue의 코드는 아래와 같아요! 🍒
</summary>


```
<template>
  <Header />
  <main>
    <router-view @throw="showErrorModal"></router-view>
    <ModalError v-if="onError" @closeModal="closeErrorModal"></ModalError>
  </main>
</template>

<style>
main {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
}
</style>

```

</details>


<br>
✅ 팀원들끼리 회의한결과 기존 레이아웃은 유지하되, 안에 들어가는 component를 감싸는 div(ex:content-wrap) 요소를 만들어서 그 요소에 min-width나 max-width를 먹이는 것으로 결정하였다.<br><br>



- template tag> div(content-wrap) >필요한 컴포넌트들 > /div > / template

<details><summary>아래 구조처럼 적용하기
</summary>


```

<template>
  <div class="content-wrap">
    <SearchBar @searchFromSearchBar="search" />
    <ModalDefault
      v-if="isSearchKeywordNone"
      @closeModal="closeRequiredKeywordModal"
    >
      <template #modal-body>검색어를 입력해주세요.</template>
    </ModalDefault>
    <OptionControll />
    <section class="meetings">
      <ul>
        <li v-for="(meeting, idx) in state.meetings" :key="idx">
          <Thumbnail :meeting="meeting" />
        </li>
      </ul>
      <div v-if="state.isResultNone" class="result-none">
        <p>찾고있는 모임이 없네요!</p>
        <p>교집합을 만들어볼까요?</p>
      </div>
    </section>
    <div class="loading-wrap">
      <LoadingRoller :isShow="state.loadingOn" />
    </div>
  </div>
</template>

<style scoped>
@import url(@/assets/css/meeting/thumbnail-list.css);

.content-wrap {
  max-width: 1200px;
}
```
</details>


