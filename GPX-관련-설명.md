# GPX 및 주행 시 이벤트 관련 설명

현재 BE에서 데이터를 처리하고자 할 때, GPX 파일 내에 존재하는 여러가지 중 lat, lon, ele, time을 받고자 합니다.

해당 수치를 기반으로 평균 속도, 최고 속도, 이동 거리, 이동 시간 등을 계산할 예정입니다.

## GPX 파일의 구조

- WayPoint
  - 즐겨찾기 같이, 특정 지점에 대한 정보와 함꼐 이름 등의 메타데이터를 추가할 수 있습니다.
  - 우리 서비스에서 사용하지 않습니다.
- Route
  - 여러개의 WayPoint로 구성되며, 특정 경로를 나타냅니다. 각 WayPoint는 순서대로 연결되어 있습니다.
  - Track과 다르게, 실제 이동 경로가 아니라 경로 "계획"에 가깝습니다.
  - 우리 서비스에서 사용하지 않습니다.
- Track
  - 실제 이동 경로를 나타내며, 여러개의 Track Segment로 구성됩니다.
  - Track Segment는 여러개의 Track Point로 구성됩니다.
  - Track Point는 lat, lon, ele, time 등의 정보를 포함합니다.
  - 우리 서비스에서는 Track Point를 위주로 데이터를 처리합니다.

## API에서 받는 Track Point의 구조

```ts
export class GpxTrackPoint {
    @ApiProperty({ description: '위도', example: 37.123456 })
    lat!: number; // 위도

    @ApiProperty({ description: '경도', example: 127.123456 })
    lon!: number;

    @ApiProperty({ description: '고도', example: 150.5, required: false })
    ele?: number; // 고도

    @ApiProperty({ description: '타임스탬프 (UTC)', example: '2023-10-05T14:48:00.000Z' })
    time!: Date;
}
```

DTO 일부를 첨부합니다.  
Swagger에서 Schema 설명을 펼치면 더욱 자세하게 확인할 수 있습니다.