## About Accordion
이슈: [#2](https://github.com/Sleepingoff/reactui/issues/2#issue-2243973592)

![image](https://github.com/Sleepingoff/reactui/assets/111721483/ab1dd3cd-67b9-4af3-a6fe-f72d4900a10e)

## Usage
```js
      <Accordion>
        {list.map(item => {
          return (
            <Accordion.Details key={item.id}>
              <Accordion.Summary onClick={handleClickSummary}>
                <Accordion.Title>{item.title}</Accordion.Title>
                <Accordion.Icon src="" alt="" />
              </Accordion.Summary>
              <Accordion.Panel>{item.contents}</Accordion.Panel>
            </Accordion.Details>
          );
        })}
      </Accordion>
```
- Accordion은 ul 태그를 사용했습니다. Accordion.Details에서 details 태그를 li 태그로 감싸주었기 때문에 별도로 li 태그로 감싸줄 필요가 없습니다.
- Accordion.Summary는 기본적으로 flex 스타일을 가지고 있습니다.
  - Title은 필수입니다. Title를 사용하지 않으면 콘솔에 경고가 출력됩니다.
  - Icon은 옵션입니다. Title의 아래에 쓰면 오른쪽 아이콘이 위에 쓰면 왼쪽 아이콘이 됩니다.
  - 물론 사용할 때 별도의 className으로 넘겨줄 수 있도록 했습니다. 

이런 구조로 만든 이유는 Accordion의 다양한 형태에 대비하기 위해서입니다.
Title에 description을 추가할 수도 있고, Panel 내부에 또 다른 아코디언을 넣을 수도 있습니다. 