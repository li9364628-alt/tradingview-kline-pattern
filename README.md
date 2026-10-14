//@version=6
indicator("K线形态｜识别与状态跟踪", shorttitle = "k线跟踪", overlay = true, max_labels_count = 450)

// =====================================================
// 一、显示
// =====================================================
showReversal = input.bool(true, "反转形态", group = "形态显示")
showContinuation = input.bool(true, "延续形态：上升三法/下降三法", group = "形态显示")
showNeutral = input.bool(false, "中性形态及内外包线", group = "形态显示")
showMarubozu = input.bool(false, "光头光脚及近似形态", group = "形态显示")
showDebug = input.bool(false, "显示检查面板", group = "形态显示")

keepLabels = input.int(180, "保留标签数量", minval = 30, maxval = 400, group = "形态显示")
labelSizeInput = input.string("小", "标签文字大小", options = ["小", "中"], group = "形态显示")

// =====================================================
// 二、形态规则
// =====================================================
recognitionMode = input.string(
     "标准", "跳空相关形态识别模式",
     options = ["标准", "近似（放宽跳空）"],
     group = "形态规则"
 )

trendLength = input.int(20, "前置趋势EMA周期", minval = 5, group = "形态规则")
trendSlopeBars = input.int(3, "EMA方向比较间隔", minval = 1, maxval = 10, group = "形态规则")
bodyLength = input.int(14, "此前平均实体参考周期", minval = 5, group = "形态规则")

dojiPct = input.float(0.10, "十字星实体/全长上限", minval = 0.01, maxval = 0.20, step = 0.01, group = "形态比例")
smallBodyPct = input.float(0.35, "小实体/全长上限", minval = 0.15, maxval = 0.45, step = 0.05, group = "形态比例")
longBodyPct = input.float(0.55, "长实体/全长下限", minval = 0.50, maxval = 0.80, step = 0.05, group = "形态比例")
longBodyMult = input.float(1.0, "长实体/此前平均实体下限", minval = 0.8, maxval = 2.0, step = 0.1, group = "形态比例")
longShadowMult = input.float(2.0, "长影线/实体下限", minval = 2.0, maxval = 4.0, step = 0.25, group = "形态比例")
shortShadowMult = input.float(0.5, "短影线/实体上限", minval = 0.0, maxval = 0.5, step = 0.1, group = "形态比例")
tweezerToleranceATR = input.float(0.03, "平顶平底容差：此前ATR倍数", minval = 0.0, maxval = 0.10, step = 0.01, group = "形态比例")

useTinyBarFilter = input.bool(false, "过滤波幅过小的形态", group = "可选过滤")
minimumRangeATR = input.float(0.20, "最小波幅/此前ATR", minval = 0.05, maxval = 1.0, step = 0.05, group = "可选过滤")

// =====================================================
// 三、后续跟踪
// 观察期以当前图表的K线根数计算，不固定为天。
// =====================================================
trackEnabled = input.bool(true, "开启形态后续跟踪", group = "状态跟踪")
showStatus = input.bool(true, "显示状态标签", group = "状态跟踪")
showWeakWarning = input.bool(true, "显示首次转强/转弱警示", group = "状态跟踪")
showRecovery = input.bool(false, "显示警示后的修复提示", group = "状态跟踪")

pendingBars = input.int(5, "形态形成后观察根数", minval = 1, maxval = 30, group = "状态跟踪")
confirmedBars = input.int(5, "方向确认后继续观察根数", minval = 1, maxval = 30, group = "状态跟踪")

boundaryBufferATR = input.float(
     0.03, "边界突破缓冲：形态形成前ATR倍数",
     minval = 0.0, maxval = 0.5, step = 0.01,
     group = "状态跟踪"
 )

weakBufferATR = input.float(
     0.10, "提前警示幅度：形态形成前ATR倍数",
     minval = 0.0, maxval = 1.0, step = 0.05,
     group = "状态跟踪"
 )

maxTracking = input.int(300, "最多同时跟踪的形态记录", minval = 50, maxval = 1000, group = "状态跟踪")

// =====================================================
// 四、标签布局
// =====================================================
avoidOverlap = input.bool(true, "邻近标签自动错层", group = "标签布局")
nearbyBars = input.int(5, "检查附近标签的K线范围", minval = 1, maxval = 20, group = "标签布局")
baseDistance = input.float(0.30, "基础距离：此前ATR倍数", minval = 0.1, maxval = 2.0, step = 0.05, group = "标签布局")
layerDistance = input.float(0.85, "错层间距：此前ATR倍数", minval = 0.2, maxval = 3.0, step = 0.05, group = "标签布局")

// =====================================================
// 五、数据类型
// phase：0待确认，1曾出现不利变化，2方向已确认。
// =====================================================
type PatternRecord
    string name
    string category
    int bias
    int born
    int bornTime
    float top
    float bottom
    float anchorClose
    float buffer
    float weakBuffer
    int phase
    bool warned
    int confirmedAt

type TextBucket
    string title
    string details
    int rank
    int direction
    int count

// =====================================================
// 六、基础数据
// =====================================================
body = math.abs(close - open)
bodyTop = math.max(open, close)
bodyBottom = math.min(open, close)
barRange = high - low
upperShadow = high - bodyTop
lowerShadow = bodyBottom - low

bull = close > open
bear = close < open
valid = barRange > 0
bodyRatio = valid ? body / barRange : 0.0
safeBody = math.max(body, syminfo.mintick)

avgBody = ta.sma(body, bodyLength)
atrValue = ta.atr(14)
trendEMA = ta.ema(close, trendLength)

isDoji = valid and bodyRatio <= dojiPct
isSmall = valid and bodyRatio <= smallBodyPct
strictMode = recognitionMode == "标准"
suffix = strictMode ? "" : "（近似）"

formationATR = math.max(nz(atrValue[1], barRange), syminfo.mintick)
labelTextSize = labelSizeInput == "小" ? size.small : size.normal

// =====================================================
// 七、工具函数
// =====================================================
f_up(int n) =>
    (
         bar_index >= trendLength + n + trendSlopeBars and
         not na(trendEMA[n + trendSlopeBars]) and
         close[n] > trendEMA[n] and
         trendEMA[n] > trendEMA[n + trendSlopeBars]
     )

f_down(int n) =>
    (
         bar_index >= trendLength + n + trendSlopeBars and
         not na(trendEMA[n + trendSlopeBars]) and
         close[n] < trendEMA[n] and
         trendEMA[n] < trendEMA[n + trendSlopeBars]
     )

f_long(int n, float referenceBody) =>
    (
         valid[n] and not na(referenceBody) and referenceBody > 0 and
         body[n] >= referenceBody * longBodyMult and
         body[n] >= barRange[n] * longBodyPct
     )

f_range_ok(int n) =>
    (
         valid[n] and
         (
              not useTinyBarFilter or
              (
                   not na(atrValue[n + 1]) and
                   barRange[n] >= atrValue[n + 1] * minimumRangeATR
               )
          )
     )

f_append(string a, string b) =>
    a == "" ? b : b == "" ? a : a + "\n\n" + b

// 保存所有详情，主名称只选一个。
// rank仅用于显示优先级，不代表胜率。
f_bucket_add(TextBucket bucket, string title, string detail, int rank, int direction) =>
    bucket.details := f_append(bucket.details, detail)
    bucket.count := bucket.count + 1
    if rank > bucket.rank
        bucket.title := title
        bucket.rank := rank
        bucket.direction := direction

// 注册每个实际匹配的形态。
// 即使不是当前主标签，也会独立保存并跟踪。
f_register(
     array<PatternRecord> records,
     TextBucket bucket,
     bool condition,
     bool enabled,
     string name,
     string category,
     int bias,
     int span,
     int rank
 ) =>
    if enabled and condition
        float patternHigh = high
        float patternLow = low

        if span > 1
            for k = 1 to span - 1
                patternHigh := math.max(patternHigh, high[k])
                patternLow := math.min(patternLow, low[k])

        string detail = (
             "【" + category + "】" + name +
             "\n组合根数：" + str.tostring(span) +
             "\n组合最高：" + str.tostring(patternHigh, format.mintick) +
             "\n组合最低：" + str.tostring(patternLow, format.mintick)
         )

        f_bucket_add(bucket, name, detail, rank, bias)

        if trackEnabled
            PatternRecord item = PatternRecord.new(
                 name, category, bias, bar_index, time,
                 patternHigh, patternLow, close,
                 formationATR * boundaryBufferATR,
                 formationATR * weakBufferATR,
                 0, false, na
             )
            array.push(records, item)

// 状态详情明确指向原形态，避免误认成当前新形态。
f_status_add(
     TextBucket bucket,
     PatternRecord item,
     string stateName,
     int rank,
     int direction
 ) =>
    string sourceTime = str.format_time(
         item.bornTime, "yyyy-MM-dd HH:mm", syminfo.timezone
     )

    string detail = (
         item.name + "：" + stateName +
         "\n原形态时间：" + sourceTime +
         "\n距形态形成：" + str.tostring(bar_index - item.born) + "根" +
         "\n组合最高：" + str.tostring(item.top, format.mintick) +
         "\n组合最低：" + str.tostring(item.bottom, format.mintick) +
         "\n边界缓冲：" + str.tostring(item.buffer, format.mintick) +
         "\n当前收盘：" + str.tostring(close, format.mintick)
     )

    f_bucket_add(
         bucket, item.name + "\n" + stateName,
         detail, rank, direction
     )

// =====================================================
// 八、背景与参考值
// =====================================================
up1 = f_up(1)
down1 = f_down(1)
up2 = f_up(2)
down2 = f_down(2)
up3 = f_up(3)
down3 = f_down(3)
up5 = f_up(5)
down5 = f_down(5)

doubleRef = avgBody[2]
tripleRef = avgBody[3]
fiveRef = avgBody[5]

longD1 = f_long(1, doubleRef)
longT0 = f_long(0, tripleRef)
longT1 = f_long(1, tripleRef)
longT2 = f_long(2, tripleRef)
longF0 = f_long(0, fiveRef)
longF4 = f_long(4, fiveRef)

range1 = f_range_ok(0)
range2 = f_range_ok(0) and f_range_ok(1)
rangeStar = f_range_ok(0) and f_range_ok(2)
range3 = f_range_ok(0) and f_range_ok(1) and f_range_ok(2)
range5 = f_range_ok(0) and f_range_ok(4)

// =====================================================
// 九、单根反转候选
// =====================================================
lowerPin = (
     range1 and not isDoji and isSmall and
     lowerShadow >= safeBody * longShadowMult and
     upperShadow <= safeBody * shortShadowMult
 )

upperPin = (
     range1 and not isDoji and isSmall and
     upperShadow >= safeBody * longShadowMult and
     lowerShadow <= safeBody * shortShadowMult
 )

hammer = down1 and lowerPin
hangingMan = up1 and lowerPin
invertedHammer = down1 and upperPin
shootingStar = up1 and upperPin and (not strictMode or bodyBottom > bodyTop[1])

// =====================================================
// 十、吞没
// =====================================================
engulfBody = (
     bodyBottom <= bodyBottom[1] and bodyTop >= bodyTop[1] and
     (bodyBottom < bodyBottom[1] or bodyTop > bodyTop[1])
 )

bullEngulf = range2 and down2 and bear[1] and bull and not isDoji[1] and not isDoji and engulfBody
bearEngulf = range2 and up2 and bull[1] and bear and not isDoji[1] and not isDoji and engulfBody

// =====================================================
// 十一、孕线与十字孕线
// =====================================================
insideBody = bodyTop < bodyTop[1] and bodyBottom > bodyBottom[1]
haramiShape = range2 and longD1 and insideBody and body <= body[1] * 0.50

bullHarami = down2 and bear[1] and haramiShape and not isDoji
bearHarami = up2 and bull[1] and haramiShape and not isDoji
bullHaramiCross = down2 and bear[1] and haramiShape and isDoji
bearHaramiCross = up2 and bull[1] and haramiShape and isDoji

// =====================================================
// 十二、刺透与乌云盖顶
// =====================================================
previousMid = (open[1] + close[1]) / 2.0
piercingOpenOK = strictMode ? open < low[1] : open <= close[1]
darkOpenOK = strictMode ? open > high[1] : open >= close[1]

piercing = (
     range2 and down2 and bear[1] and longD1 and bull and
     piercingOpenOK and close > previousMid and close < open[1]
 )

darkCloud = (
     range2 and up2 and bull[1] and longD1 and bear and
     darkOpenOK and close < previousMid and close > open[1]
 )

// =====================================================
// 十三、平底与平顶
// =====================================================
tweezerTolerance = math.max(
     syminfo.mintick,
     nz(atrValue[1], 0.0) * tweezerToleranceATR
 )

tweezerBottom = (
     range2 and down2 and bear[1] and bull and
     not isDoji[1] and not isDoji and
     math.abs(low - low[1]) <= tweezerTolerance
 )

tweezerTop = (
     range2 and up2 and bull[1] and bear and
     not isDoji[1] and not isDoji and
     math.abs(high - high[1]) <= tweezerTolerance
 )

// =====================================================
// 十四、启明星、黄昏星
// =====================================================
firstMid = (open[2] + close[2]) / 2.0
smallMiddle = valid[1] and isSmall[1] and body[1] <= body[2] * 0.50

morningPositionOK = strictMode ? bodyTop[1] < bodyBottom[2] : bodyTop[1] <= firstMid
eveningPositionOK = strictMode ? bodyBottom[1] > bodyTop[2] : bodyBottom[1] >= firstMid

morningBase = (
     rangeStar and down3 and bear[2] and longT2 and
     smallMiddle and morningPositionOK and bull and longT0 and
     close > firstMid and close > bodyTop[1]
 )

eveningBase = (
     rangeStar and up3 and bull[2] and longT2 and
     smallMiddle and eveningPositionOK and bear and longT0 and
     close < firstMid and close < bodyBottom[1]
 )

morningDojiStar = morningBase and isDoji[1]
eveningDojiStar = eveningBase and isDoji[1]
morningStar = morningBase and not isDoji[1]
eveningStar = eveningBase and not isDoji[1]

// =====================================================
// 十五、三白兵、三只乌鸦
// =====================================================
openInsidePrevious = open > bodyBottom[1] and open < bodyTop[1]
threeLong = longT0 and longT1 and longT2

whiteSoldiers = (
     range3 and down3 and bull and bull[1] and bull[2] and
     threeLong and close > close[1] and close[1] > close[2] and
     openInsidePrevious and openInsidePrevious[1] and
     upperShadow <= body * 0.50 and
     upperShadow[1] <= body[1] * 0.50 and
     upperShadow[2] <= body[2] * 0.50
 )

blackCrows = (
     range3 and up3 and bear and bear[1] and bear[2] and
     threeLong and close < close[1] and close[1] < close[2] and
     openInsidePrevious and openInsidePrevious[1] and
     lowerShadow <= body * 0.50 and
     lowerShadow[1] <= body[1] * 0.50 and
     lowerShadow[2] <= body[2] * 0.50
 )

// =====================================================
// 十六、上升三法、下降三法
// =====================================================
middleWithinFirst = (
     valid[1] and valid[2] and valid[3] and
     high[1] <= high[4] and low[1] >= low[4] and
     high[2] <= high[4] and low[2] >= low[4] and
     high[3] <= high[4] and low[3] >= low[4]
 )

middleSmall = (
     body[1] <= body[4] * 0.50 and
     body[2] <= body[4] * 0.50 and
     body[3] <= body[4] * 0.50
 )

middleBearCount = (bear[1] ? 1 : 0) + (bear[2] ? 1 : 0) + (bear[3] ? 1 : 0)
middleBullCount = (bull[1] ? 1 : 0) + (bull[2] ? 1 : 0) + (bull[3] ? 1 : 0)

risingThree = (
     range5 and up5 and bull[4] and longF4 and
     middleWithinFirst and middleSmall and middleBearCount >= 2 and
     bull and longF0 and close > close[4]
 )

fallingThree = (
     range5 and down5 and bear[4] and longF4 and
     middleWithinFirst and middleSmall and middleBullCount >= 2 and
     bear and longF0 and close < close[4]
 )

// =====================================================
// 十七、中性与实体描述，默认不显示
// =====================================================
dragonflyDoji = range1 and isDoji and lowerShadow >= barRange * 0.60 and upperShadow <= barRange * 0.10
gravestoneDoji = range1 and isDoji and upperShadow >= barRange * 0.60 and lowerShadow <= barRange * 0.10
longLeggedDoji = range1 and isDoji and upperShadow >= barRange * 0.30 and lowerShadow >= barRange * 0.30
normalDoji = range1 and isDoji and not dragonflyDoji and not gravestoneDoji and not longLeggedDoji

spinningTop = range1 and not isDoji and isSmall and upperShadow > body and lowerShadow > body
insideBar = range2 and high < high[1] and low > low[1]
outsideBar = range2 and high > high[1] and low < low[1]

zeroTolerance = syminfo.mintick * 0.01
exactMarubozu = range1 and not isDoji and upperShadow <= zeroTolerance and lowerShadow <= zeroTolerance
nearMarubozu = (
     range1 and not isDoji and bodyRatio >= 0.90 and
     upperShadow <= barRange * 0.05 and lowerShadow <= barRange * 0.05 and
     not exactMarubozu
 )

// =====================================================
// 十八、记录容器和当前K线输出
// =====================================================
var array<PatternRecord> records = array.new<PatternRecord>()
var array<label> savedLabels = array.new<label>()
var array<int> savedSides = array.new<int>()

var int expiredCount = 0
var int capacityRemovedCount = 0

TextBucket shapeBucket = TextBucket.new("", "", 0, 0, 0)
TextBucket stateBucket = TextBucket.new("", "", 0, 0, 0)

bool newBullShape = false
bool newBearShape = false
bool confirmationEvent = false
bool failureEvent = false
bool returnEvent = false
bool warningEvent = false

// =====================================================
// 十九、先处理已有形态的后续状态
// 再注册当前新形态，避免形成当天就给自己确认。
// =====================================================
if barstate.isconfirmed
    if trackEnabled
        int i = array.size(records) - 1

        while i >= 0
            PatternRecord item = array.get(records, i)
            int age = bar_index - item.born
            bool removeItem = false

            bool timedOut = (
                 item.phase == 2 ?
                 bar_index - item.confirmedAt > confirmedBars :
                 age > pendingBars
             )

            if timedOut
                removeItem := true
                expiredCount += 1

            else if age > 0
                // ---------- 尚未确认 ----------
                if item.phase != 2
                    // 中性形态不先指定方向，只观察区间突破。
                    if item.bias == 0
                        if close > item.top + item.buffer
                            item.bias := 1
                            item.phase := 2
                            item.confirmedAt := bar_index
                            confirmationEvent := true
                            if showStatus
                                f_status_add(stateBucket, item, "区间向上突破", 70, 1)

                        else if close < item.bottom - item.buffer
                            item.bias := -1
                            item.phase := 2
                            item.confirmedAt := bar_index
                            confirmationEvent := true
                            if showStatus
                                f_status_add(stateBucket, item, "区间向下跌破", 70, -1)

                    else
                        bool invalid = (
                             item.bias == 1 ?
                             close < item.bottom - item.buffer :
                             close > item.top + item.buffer
                         )

                        bool confirmed = (
                             item.bias == 1 ?
                             close > item.top + item.buffer :
                             close < item.bottom - item.buffer
                         )

                        bool adverse = (
                             item.bias == 1 ?
                             close < item.anchorClose - item.weakBuffer :
                             close > item.anchorClose + item.weakBuffer
                         )

                        bool recovered = (
                             item.bias == 1 ?
                             close >= item.anchorClose :
                             close <= item.anchorClose
                         )

                        if invalid
                            failureEvent := true
                            if showStatus
                                f_status_add(stateBucket, item, "形态失效", 100, -item.bias)
                            removeItem := true

                        else if confirmed
                            item.phase := 2
                            item.confirmedAt := bar_index
                            confirmationEvent := true
                            if showStatus
                                f_status_add(
                                     stateBucket, item,
                                     item.bias == 1 ? "转强确认" : "转弱确认",
                                     70, item.bias
                                 )

                        else if adverse
                            if not item.warned
                                warningEvent := true
                                if showStatus and showWeakWarning
                                    f_status_add(
                                         stateBucket, item,
                                         item.bias == 1 ? "转弱警示" : "转强警示",
                                         40, -item.bias
                                     )
                                item.warned := true

                            item.phase := 1

                        else if item.phase == 1 and recovered
                            item.phase := 0
                            if showStatus and showRecovery
                                f_status_add(stateBucket, item, "不利变化后修复", 30, item.bias)

                // ---------- 已经确认 ----------
                else
                    bool invalidAfterConfirmation = (
                         item.bias == 1 ?
                         close < item.bottom - item.buffer :
                         close > item.top + item.buffer
                     )

                    // 回到突破位内侧，使用缓冲形成迟滞区。
                    bool returnedInside = (
                         item.bias == 1 ?
                         close < item.top - item.buffer :
                         close > item.bottom + item.buffer
                     )

                    if invalidAfterConfirmation
                        failureEvent := true
                        if showStatus
                            f_status_add(stateBucket, item, "确认后失效", 110, -item.bias)
                        removeItem := true

                    else if returnedInside
                        returnEvent := true
                        if showStatus
                            f_status_add(
                                 stateBucket, item,
                                 item.bias == 1 ? "突破后回落" : "跌破后收回",
                                 90, -item.bias
                             )
                        removeItem := true

            if removeItem
                array.remove(records, i)

            i -= 1

    // =================================================
    // 二十、注册当前K线完成的全部内置形态
    // =================================================
    f_register(records, shapeBucket, morningDojiStar, showReversal, "十字启明星" + suffix, "反转候选", 1, 3, 100)
    f_register(records, shapeBucket, eveningDojiStar, showReversal, "十字黄昏星" + suffix, "反转候选", -1, 3, 100)
    f_register(records, shapeBucket, morningStar, showReversal, "启明星" + suffix, "反转候选", 1, 3, 95)
    f_register(records, shapeBucket, eveningStar, showReversal, "黄昏星" + suffix, "反转候选", -1, 3, 95)
    f_register(records, shapeBucket, whiteSoldiers, showReversal, "三白兵", "反转候选", 1, 3, 90)
    f_register(records, shapeBucket, blackCrows, showReversal, "三只乌鸦", "反转候选", -1, 3, 90)

    f_register(records, shapeBucket, bullEngulf, showReversal, "看涨吞没", "反转候选", 1, 2, 85)
    f_register(records, shapeBucket, bearEngulf, showReversal, "看跌吞没", "反转候选", -1, 2, 85)
    f_register(records, shapeBucket, bullHaramiCross, showReversal, "看涨十字孕线", "反转候选", 1, 2, 80)
    f_register(records, shapeBucket, bearHaramiCross, showReversal, "看跌十字孕线", "反转候选", -1, 2, 80)
    f_register(records, shapeBucket, bullHarami, showReversal, "看涨孕线", "反转候选", 1, 2, 75)
    f_register(records, shapeBucket, bearHarami, showReversal, "看跌孕线", "反转候选", -1, 2, 75)
    f_register(records, shapeBucket, piercing, showReversal, "刺透形态" + suffix, "反转候选", 1, 2, 74)
    f_register(records, shapeBucket, darkCloud, showReversal, "乌云盖顶" + suffix, "反转候选", -1, 2, 74)

    f_register(records, shapeBucket, hammer, showReversal, "锤头线", "反转候选", 1, 1, 70)
    f_register(records, shapeBucket, hangingMan, showReversal, "上吊线", "反转候选", -1, 1, 70)
    f_register(records, shapeBucket, invertedHammer, showReversal, "倒锤头线", "反转候选", 1, 1, 69)
    f_register(records, shapeBucket, shootingStar, showReversal, "射击之星" + suffix, "反转候选", -1, 1, 69)
    f_register(records, shapeBucket, tweezerBottom, showReversal, "平底形态", "反转候选", 1, 2, 65)
    f_register(records, shapeBucket, tweezerTop, showReversal, "平顶形态", "反转候选", -1, 2, 65)

    f_register(records, shapeBucket, risingThree, showContinuation, "上升三法", "延续候选", 1, 5, 88)
    f_register(records, shapeBucket, fallingThree, showContinuation, "下降三法", "延续候选", -1, 5, 88)

    f_register(records, shapeBucket, dragonflyDoji, showNeutral, "蜻蜓十字星", "中性区间", 0, 1, 40)
    f_register(records, shapeBucket, gravestoneDoji, showNeutral, "墓碑十字星", "中性区间", 0, 1, 40)
    f_register(records, shapeBucket, longLeggedDoji, showNeutral, "长脚十字星", "中性区间", 0, 1, 35)
    f_register(records, shapeBucket, normalDoji, showNeutral, "普通十字星", "中性区间", 0, 1, 30)
    f_register(records, shapeBucket, spinningTop, showNeutral, "纺锤线", "中性区间", 0, 1, 29)
    f_register(records, shapeBucket, insideBar, showNeutral, "内包线", "中性区间", 0, 2, 25)
    f_register(records, shapeBucket, outsideBar, showNeutral, "外包线", "中性区间", 0, 2, 24)

    // 光头光脚按自身方向跟踪区间延续，
    // 不将其称为独立反转形态。
    f_register(records, shapeBucket, exactMarubozu and bull, showMarubozu, "阳线光头光脚", "实体延续观察", 1, 1, 20)
    f_register(records, shapeBucket, exactMarubozu and bear, showMarubozu, "阴线光头光脚", "实体延续观察", -1, 1, 20)
    f_register(records, shapeBucket, nearMarubozu and bull, showMarubozu, "近似阳线光头光脚", "实体延续观察", 1, 1, 19)
    f_register(records, shapeBucket, nearMarubozu and bear, showMarubozu, "近似阴线光头光脚", "实体延续观察", -1, 1, 19)

    newBullShape := (
         (showReversal and (
              morningBase or whiteSoldiers or bullEngulf or
              bullHarami or bullHaramiCross or piercing or
              hammer or invertedHammer or tweezerBottom
          )) or
         (showContinuation and risingThree) or
         (showMarubozu and bull and (exactMarubozu or nearMarubozu))
     )

    newBearShape := (
         (showReversal and (
              eveningBase or blackCrows or bearEngulf or
              bearHarami or bearHaramiCross or darkCloud or
              hangingMan or shootingStar or tweezerTop
          )) or
         (showContinuation and fallingThree) or
         (showMarubozu and bear and (exactMarubozu or nearMarubozu))
     )

    // 不同跨度可能同时产生相反候选。
    if newBullShape and newBearShape
        shapeBucket.title := "新形态方向分歧"
        shapeBucket.direction := 0

    // 达到容量时移除最旧记录，不将它算作失败。
    while array.size(records) > maxTracking
        array.shift(records)
        capacityRemovedCount += 1

// =====================================================
// 二十一、合并主图输出
// 每根最多一个标签：状态优先，其余放悬停详情。
// =====================================================
string finalTitle = ""
string finalDetails = ""
int finalDirection = 0

if stateBucket.count > 0
    finalTitle := stateBucket.title
    finalDirection := stateBucket.direction

    if stateBucket.count > 1
        finalTitle += "\n另" + str.tostring(stateBucket.count - 1) + "项状态"

    finalDetails := "【本根触发的后续状态】\n" + stateBucket.details

    if shapeBucket.count > 0
        finalDetails := f_append(
             finalDetails,
             "【本根新形成的形态】\n" + shapeBucket.details
         )

else if shapeBucket.count > 0
    finalTitle := shapeBucket.title
    finalDirection := shapeBucket.direction

    if shapeBucket.count > 1
        finalTitle += "\n另" + str.tostring(shapeBucket.count - 1) + "项匹配"

    finalDetails := "【本根新形成的形态】\n" + shapeBucket.details

// =====================================================
// 二十二、错层标签
// =====================================================
layoutATR = math.max(formationATR, syminfo.mintick * 10)
baseGap = math.max(layoutATR * baseDistance, syminfo.mintick * 5)
layerGap = math.max(layoutATR * layerDistance, syminfo.mintick * 10)

if barstate.isconfirmed and finalTitle != ""
    int side = finalDirection == 1 ? 1 : -1
    float labelY = side == 1 ? low - baseGap : high + baseGap

    if avoidOverlap and array.size(savedLabels) > 0
        for attempt = 0 to nearbyBars + 1
            bool moved = false
            int j = array.size(savedLabels) - 1

            while j >= 0
                label oldLabel = array.get(savedLabels, j)

                if bar_index - label.get_x(oldLabel) > nearbyBars
                    break

                if array.get(savedSides, j) == side
                    float oldY = label.get_y(oldLabel)

                    if math.abs(labelY - oldY) < layerGap
                        labelY := side == 1 ? oldY - layerGap : oldY + layerGap
                        moved := true
                        break

                j -= 1

            if not moved
                break

    color labelColor = (
         finalDirection == 1 ? color.new(#089981, 10) :
         finalDirection == -1 ? color.new(#F23645, 10) :
         color.new(color.gray, 10)
     )

    string tooltipText = (
         finalDetails +
         "\n\n当前K线收盘：" + str.tostring(close, format.mintick) +
         "\n识别模式：" + recognitionMode +
         "\n颜色表达本次变化方向，不等于买卖指令。" +
         "\n原形态与后续状态分别记录，不回填未来结果。" +
         "\n状态确认仅指本脚本边界规则，不保证趋势持续。"
     )

    label createdLabel = label.new(
         x = bar_index,
         y = labelY,
         xloc = xloc.bar_index,
         yloc = yloc.price,
         text = finalTitle,
         style = side == 1 ? label.style_label_up : label.style_label_down,
         color = labelColor,
         textcolor = color.white,
         size = labelTextSize,
         tooltip = tooltipText
     )

    array.push(savedLabels, createdLabel)
    array.push(savedSides, side)

while array.size(savedLabels) > keepLabels
    label.delete(array.shift(savedLabels))
    array.shift(savedSides)

// =====================================================
// 二十三、最新已收盘K线检查面板
// =====================================================
var table panel = table.new(
     position.top_right, 2, 8,
     bgcolor = color.new(color.black, 15),
     frame_color = color.gray,
     frame_width = 1,
     border_width = 1
 )

if barstate.islastconfirmedhistory or (barstate.islast and barstate.isconfirmed)
    if showDebug
        string trendText = up1 ? "上涨背景" : down1 ? "下跌背景" : "未满足"
        string upperText = body > 0 ? str.tostring(upperShadow / body, "#.00") : "零实体"
        string lowerText = body > 0 ? str.tostring(lowerShadow / body, "#.00") : "零实体"

        table.cell(panel, 0, 0, "形态与跟踪", text_color = color.white, bgcolor = color.blue)
        table.cell(panel, 1, 0, recognitionMode, text_color = color.white, bgcolor = color.blue)

        table.cell(panel, 0, 1, "实体/全长", text_color = color.white)
        table.cell(panel, 1, 1, str.tostring(bodyRatio * 100, "#.0") + "%", text_color = color.white)

        table.cell(panel, 0, 2, "上影/下影与实体比", text_color = color.white)
        table.cell(panel, 1, 2, upperText + " / " + lowerText, text_color = color.white)

        table.cell(panel, 0, 3, "单根形态前置趋势", text_color = color.white)
        table.cell(panel, 1, 3, trendText, text_color = color.white)

        table.cell(panel, 0, 4, "当前跟踪记录", text_color = color.white)
        table.cell(panel, 1, 4, str.tostring(array.size(records)), text_color = color.yellow)

        table.cell(panel, 0, 5, "超时结束记录", text_color = color.white)
        table.cell(panel, 1, 5, str.tostring(expiredCount), text_color = color.silver)

        table.cell(panel, 0, 6, "容量移除记录", text_color = color.white)
        table.cell(panel, 1, 6, str.tostring(capacityRemovedCount), text_color = color.silver)

        table.cell(panel, 0, 7, "本根主标签", text_color = color.white)
        table.cell(panel, 1, 7, finalTitle == "" ? "无" : finalTitle, text_color = color.white)
    else
        table.clear(panel, 0, 0, 1, 7)

// =====================================================
// 二十四、提醒
// 提醒不会自动创建，需在TradingView中手动选择。
// =====================================================
alertcondition(
     barstate.isconfirmed and newBullShape,
     title = "新看涨候选形态",
     message = "{{ticker}} {{interval}} 形成新的看涨候选，请查看图表。"
 )

alertcondition(
     barstate.isconfirmed and newBearShape,
     title = "新看跌候选形态",
     message = "{{ticker}} {{interval}} 形成新的看跌候选，请查看图表。"
 )

alertcondition(
     barstate.isconfirmed and showStatus and confirmationEvent,
     title = "形态方向获得确认",
     message = "{{ticker}} {{interval}} 有历史形态触发方向确认，请查看原形态及边界。"
 )

alertcondition(
     barstate.isconfirmed and showStatus and failureEvent,
     title = "形态失效",
     message = "{{ticker}} {{interval}} 有历史形态触发失效条件，请查看图表。"
 )

alertcondition(
     barstate.isconfirmed and showStatus and returnEvent,
     title = "突破后回落或跌破后收回",
     message = "{{ticker}} {{interval}} 已确认形态重新回到突破位内侧，请查看详情。"
 )

alertcondition(
     barstate.isconfirmed and showStatus and showWeakWarning and warningEvent,
     title = "形态后出现不利变化",
     message = "{{ticker}} {{interval}} 有历史形态出现首次转强/转弱警示，尚不等于失效。"
 )
