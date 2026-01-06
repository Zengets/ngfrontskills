# 数据处理规范

## 1. 时间格式化

项目统一使用 `dayjs` 进行时间处理。

### 1.1 展示时间
后端通常返回时间戳（毫秒），前端展示时需格式化：

```javascript
import dayjs from 'dayjs';

// 格式: YYYY-MM-DD HH:mm:ss
const timeStr = dayjs(timestamp).format('YYYY-MM-DD HH:mm:ss');
```

### 1.2 查询时间范围
对于日期范围选择器，通常需要将其转化为开始和结束两个时间戳传给后端：

```javascript
search: {
  transform: (value) => {
    if (!value || value.length !== 2) return {};
    return {
      startTime: value[0] ? dayjs(value[0]).valueOf() : undefined,
      endTime: value[1] ? dayjs(value[1]).valueOf() : undefined,
    };
  },
}
```

## 2. 字段映射 (DataIndex)

表格列定义中的 `dataIndex` 必须与后端接口返回的 JSON 字段名**完全一致**。

```javascript
// 后端返回: { firstAlarmTime: 1735199425000 }
{
  title: "首次报警时间",
  dataIndex: "firstAlarmTime",  // ✅ 必须一致
  render: (_, row) => {
    // 渲染逻辑
    return row.firstAlarmTime ? dayjs(row.firstAlarmTime).format('YYYY-MM-DD HH:mm:ss') : '-';
  }
}
```
