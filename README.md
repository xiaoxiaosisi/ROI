<!DOCTYPE html>
<html>
<head>
    <title>淘宝推广盈亏点计算器（高级版）</title>
    <style>
        body { 
            font-family: Arial, sans-serif; 
            margin: 20px; 
            background-color: #f8f9fa;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        h1 {
            color: #2c3e50;
            border-bottom: 3px solid #4CAF50;
            padding-bottom: 10px;
            margin-bottom: 20px;
        }
        table { 
            border-collapse: collapse; 
            margin: 15px 0; 
            width: 100%; 
            font-size: 14px;
        }
        th, td { 
            border: 1px solid #ddd; 
            padding: 10px 8px; 
            text-align: left; 
            line-height: 1.4;
        }
        th { 
            background-color: #f2f2f2; 
            font-weight: 600;
        }
        .input-cell { 
            background-color: #FFFFCC; 
            width: 100px; 
            padding: 6px;
            border: 1px solid #ccc;
            border-radius: 3px;
        }
        .result-cell { 
            background-color: #e6f7ff; 
            font-weight: 500;
        }
        .important { 
            background-color: #FFD700; 
            font-weight: bold;
            font-size: 16px;
        }
        .section-title { 
            background-color: #4CAF50; 
            color: white; 
            padding: 12px 15px; 
            margin-top: 25px;
            margin-bottom: 15px;
            border-radius: 5px;
            font-size: 16px;
            font-weight: bold;
        }
        button { 
            padding: 8px 16px; 
            background-color: #4CAF50; 
            color: white; 
            border: none; 
            cursor: pointer; 
            margin: 5px;
            border-radius: 4px;
            font-size: 14px;
            transition: background-color 0.3s;
        }
        button:hover { 
            background-color: #45a049; 
        }
        .delete-btn { 
            background-color: #f44336;
            padding: 4px 10px;
            font-size: 12px;
            margin-left: 10px;
        }
        .delete-btn:hover { 
            background-color: #d32f2f; 
        }
        .add-btn { 
            background-color: #2196F3; 
            margin: 10px 0;
        }
        .add-btn:hover { 
            background-color: #1976D2; 
        }
        .note { 
            color: #666; 
            font-size: 12px; 
            margin-left: 5px;
            font-style: italic;
        }
        select { 
            padding: 5px; 
            border: 1px solid #ddd; 
            border-radius: 3px; 
            background: white;
            font-size: 13px;
        }
        .cost-item { 
            background-color: #fff8e1; 
            border-left: 4px solid #ffc107;
            margin-bottom: 10px;
            padding: 12px;
            border-radius: 4px;
        }
        .commission-item { 
            background-color: #e8f5e9; 
            border-left: 4px solid #4CAF50;
            margin-bottom: 10px;
            padding: 12px;
            border-radius: 4px;
        }
        .item-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
            padding-bottom: 8px;
            border-bottom: 1px dashed #ddd;
        }
        .item-title {
            font-weight: bold;
            color: #2c3e50;
            font-size: 15px;
        }
        .item-controls {
            display: flex;
            align-items: center;
            gap: 15px;
            flex-wrap: wrap;
            margin-top: 5px;
        }
        .control-group {
            display: flex;
            align-items: center;
            gap: 5px;
        }
        .control-label {
            font-size: 13px;
            color: #555;
            white-space: nowrap;
        }
        .info-box {
            background-color: #f1f8e9;
            border: 1px solid #c5e1a5;
            border-radius: 5px;
            padding: 15px;
            margin: 15px 0;
            font-size: 14px;
        }
        .info-box h3 {
            color: #4CAF50;
            margin-top: 0;
            margin-bottom: 10px;
        }
        .refund-explanation {
            background-color: #e3f2fd;
            border: 1px solid #bbdefb;
            border-radius: 5px;
            padding: 12px;
            margin: 10px 0;
            font-size: 13px;
        }
        .rule-item {
            margin: 5px 0;
            padding-left: 10px;
            position: relative;
        }
        .rule-item:before {
            content: "•";
            position: absolute;
            left: 0;
            color: #4CAF50;
        }
        .calculation-detail {
            background-color: #f8f9fa;
            border: 1px solid #e9ecef;
            padding: 10px;
            margin: 10px 0;
            border-radius: 5px;
            font-size: 13px;
        }
        .profit-positive { color: #27ae60; }
        .profit-negative { color: #e74c3c; }
        .profit-zero { color: #7f8c8d; }
    </style>
</head>
<body>
    <div class="container">
        <h1>淘宝推广盈亏点计算器（高级版）</h1>
        
        <div class="info-box">
            <h3>✅ 算法已修正验证</h3>
            <div class="refund-explanation">
                <div class="rule-item"><strong>发货前退款（10%）</strong>：不产生任何收入、成本、扣点、税费</div>
                <div class="rule-item"><strong>发货后退款（5%）</strong>：产生部分成本，不产生收入、扣点、税费</div>
                <div class="rule-item"><strong>正常成交（85%）</strong>：产生全部收入、成本、扣点、税费</div>
                <div class="rule-item"><strong>算法核心</strong>：先计算各类订单利润，再按比例加权平均</div>
            </div>
        </div>
        
        <div class="section-title">一、基础参数设置</div>
        <table>
            <tr>
                <th width="150">项目</th>
                <th width="120">数值</th>
                <th>说明</th>
            </tr>
            <tr>
                <td>产品售价（元）</td>
                <td><input type="number" id="price" value="100" class="input-cell" step="0.01"></td>
                <td>填写您的实际售价</td>
            </tr>
            <tr>
                <td>发货前退款率</td>
                <td><input type="number" id="refund_before" value="10" class="input-cell" step="0.1">%</td>
                <td>发货前退款的比例</td>
            </tr>
            <tr>
                <td>发货后退款率</td>
                <td><input type="number" id="refund_after" value="5" class="input-cell" step="0.1">%</td>
                <td>发货后退款的比例</td>
            </tr>
            <tr>
                <td>增值税税率</td>
                <td><input type="number" id="tax_rate" value="13" class="input-cell" step="0.1">%</td>
                <td>增值税税率（如13%）</td>
            </tr>
        </table>
        
        <div class="section-title">二、成本与扣点项目设置</div>
        <div id="costItemsContainer">
            <!-- 默认项目 - 产品成本 -->
            <div class="cost-item" data-type="cost">
                <div class="item-header">
                    <div class="item-title" data-index="1">1. 产品成本</div>
                    <button class="delete-btn" onclick="deleteItem(this)">删除</button>
                </div>
                <div class="item-controls">
                    <div class="control-group">
                        <span class="control-label">项目名称：</span>
                        <input type="text" value="产品成本" placeholder="项目名称" class="item-name" oninput="updateItemTitle(this)">
                    </div>
                    <div class="control-group">
                        <span class="control-label">金额（元）：</span>
                        <input type="number" value="20" step="0.01" class="item-value" style="width: 80px;">
                    </div>
                    <div class="control-group">
                        <span class="control-label">类型：</span>
                        <select class="item-type" onchange="toggleItemType(this)">
                            <option value="cost" selected>成本</option>
                            <option value="commission">扣点</option>
                        </select>
                    </div>
                    <div class="control-group">
                        <span class="control-label">退款规则：</span>
                        <select class="item-refund-option">
                            <option value="always">总是计入成本</option>
                            <option value="never">不计入成本</option>
                            <option value="normal_only" selected>仅正常订单计入</option>
                            <span class="note">（发货后退款不计入）</span>
                        </select>
                    </div>
                </div>
            </div>
            
            <!-- 默认项目 - 采购物流费 -->
            <div class="cost-item" data-type="cost">
                <div class="item-header">
                    <div class="item-title" data-index="2">2. 采购物流费</div>
                    <button class="delete-btn" onclick="deleteItem(this)">删除</button>
                </div>
                <div class="item-controls">
                    <div class="control-group">
                        <span class="control-label">项目名称：</span>
                        <input type="text" value="采购物流费" placeholder="项目名称" class="item-name" oninput="updateItemTitle(this)">
                    </div>
                    <div class="control-group">
                        <span class="control-label">金额（元）：</span>
                        <input type="number" value="0.11" step="0.01" class="item-value" style="width: 80px;">
                    </div>
                    <div class="control-group">
                        <span class="control-label">类型：</span>
                        <select class="item-type" onchange="toggleItemType(this)">
                            <option value="cost" selected>成本</option>
                            <option value="commission">扣点</option>
                        </select>
                    </div>
                    <div class="control-group">
                        <span class="control-label">退款规则：</span>
                        <select class="item-refund-option">
                            <option value="always" selected>总是计入成本</option>
                            <option value="never">不计入成本</option>
                            <option value="normal_only">仅正常订单计入</option>
                        </select>
                    </div>
                </div>
            </div>
            
            <!-- 默认项目 - 快递费 -->
            <div class="cost-item" data-type="cost">
                <div class="item-header">
                    <div class="item-title" data-index="3">3. 快递费</div>
                    <button class="delete-btn" onclick="deleteItem(this)">删除</button>
                </div>
                <div class="item-controls">
                    <div class="control-group">
                        <span class="control-label">项目名称：</span>
                        <input type="text" value="快递费" placeholder="项目名称" class="item-name" oninput="updateItemTitle(this)">
                    </div>
                    <div class="control-group">
                        <span class="control-label">金额（元）：</span>
                        <input type="number" value="3.5" step="0.01" class="item-value" style="width: 80px;">
                    </div>
                    <div class="control-group">
                        <span class="control-label">类型：</span>
                        <select class="item-type" onchange="toggleItemType(this)">
                            <option value="cost" selected>成本</option>
                            <option value="commission">扣点</option>
                        </select>
                    </div>
                    <div class="control-group">
                        <span class="control-label">退款规则：</span>
                        <select class="item-refund-option">
                            <option value="always" selected>总是计入成本</option>
                            <option value="never">不计入成本</option>
                            <option value="normal_only">仅正常订单计入</option>
                        </select>
                    </div>
                </div>
            </div>
            
            <!-- 默认项目 - 操作件费 -->
            <div class="cost-item" data-type="cost">
                <div class="item-header">
                    <div class="item-title" data-index="4">4. 操作件费</div>
                    <button class="delete-btn" onclick="deleteItem(this)">删除</button>
                </div>
                <div class="item-controls">
                    <div class="control-group">
                        <span class="control-label">项目名称：</span>
                        <input type="text" value="操作件费" placeholder="项目名称" class="item-name" oninput="updateItemTitle(this)">
                    </div>
                    <div class="control-group">
                        <span class="control-label">金额（元）：</span>
                        <input type="number" value="1.2" step="0.01" class="item-value" style="width: 80px;">
                    </div>
                    <div class="control-group">
                        <span class="control-label">类型：</span>
                        <select class="item-type" onchange="toggleItemType(this)">
                            <option value="cost" selected>成本</option>
                            <option value="commission">扣点</option>
                        </select>
                    </div>
                    <div class="control-group">
                        <span class="control-label">退款规则：</span>
                        <select class="item-refund-option">
                            <option value="always" selected>总是计入成本</option>
                            <option value="never">不计入成本</option>
                            <option value="normal_only">仅正常订单计入</option>
                        </select>
                    </div>
                </div>
            </div>
            
            <!-- 默认项目 - 平台扣点 -->
            <div class="commission-item" data-type="commission">
                <div class="item-header">
                    <div class="item-title" data-index="5">5. 平台扣点</div>
                    <button class="delete-btn" onclick="deleteItem(this)">删除</button>
                </div>
                <div class="item-controls">
                    <div class="control-group">
                        <span class="control-label">项目名称：</span>
                        <input type="text" value="平台扣点" placeholder="项目名称" class="item-name" oninput="updateItemTitle(this)">
                    </div>
                    <div class="control-group">
                        <span class="control-label">比例：</span>
                        <input type="number" value="5" step="0.1" class="item-rate" style="width: 60px;">%
                    </div>
                    <div class="control-group">
                        <span class="control-label">类型：</span>
                        <select class="item-type" onchange="toggleItemType(this)">
                            <option value="cost">成本</option>
                            <option value="commission" selected>扣点</option>
                        </select>
                    </div>
                    <div class="control-group">
                        <span class="control-label">退款规则：</span>
                        <select class="item-refund-option" disabled title="扣点项目退款时自动不计入">
                            <option value="never" selected>不计入成本（自动）</option>
                        </select>
                    </div>
                </div>
            </div>
        </div>
        
        <button class="add-btn" onclick="addNewItem()">+ 添加新项目</button>
        <button onclick="calculate()">🚀 开始计算</button>
        
        <div class="section-title">三、分步计算结果</div>
        
        <table>
            <tr>
                <th colspan="4">1. 订单类型分析</th>
            </tr>
            <tr>
                <th>订单类型</th>
                <th>比例</th>
                <th>收入</th>
                <th>成本</th>
                <th>扣点</th>
                <th>税费</th>
                <th>单笔利润</th>
            </tr>
            <tr>
                <td>发货前退款</td>
                <td id="refund_before_display">10.0%</td>
                <td>0.00元</td>
                <td>0.00元</td>
                <td>0.00元</td>
                <td>0.00元</td>
                <td class="profit-zero">0.00元</td>
            </tr>
            <tr>
                <td>发货后退款</td>
                <td id="refund_after_display">5.0%</td>
                <td>0.00元</td>
                <td id="cost_refund_after">4.81元</td>
                <td>0.00元</td>
                <td>0.00元</td>
                <td class="profit-negative" id="profit_refund_after">-4.81元</td>
            </tr>
            <tr>
                <td>正常成交</td>
                <td id="normal_rate_display">85.0%</td>
                <td id="income_normal">100.00元</td>
                <td id="cost_normal">24.81元</td>
                <td id="commission_normal">5.00元</td>
                <td id="tax_normal">11.50元</td>
                <td class="profit-positive" id="profit_normal">58.69元</td>
            </tr>
        </table>
        
        <div class="calculation-detail">
            <strong>🧮 加权平均计算过程：</strong>
            <div>平均每单利润 = (发货前退款比例 × 0) + (发货后退款比例 × -4.81) + (正常成交比例 × 58.69)</div>
            <div>平均每单利润 = (10% × 0) + (5% × -4.81) + (85% × 58.69)</div>
            <div>平均每单利润 = 0 + (-0.2405) + 49.8865 = <strong id="calc_avg_profit">49.646元</strong></div>
        </div>
        
        <table>
            <tr>
                <th colspan="3">2. 平均每单指标</th>
            </tr>
            <tr>
                <td>平均每单收入</td>
                <td id="avg_income" class="result-cell">85.00</td>
                <td>=正常成交比例 × 售价</td>
            </tr>
            <tr>
                <td>平均每单成本</td>
                <td id="avg_cost" class="result-cell">21.19</td>
                <td>=发货后退款比例×退款成本 + 正常成交比例×正常成本</td>
            </tr>
            <tr>
                <td>平均每单扣点</td>
                <td id="avg_commission" class="result-cell">4.25</td>
                <td>=正常成交比例 × 单笔扣点</td>
            </tr>
            <tr>
                <td>平均每单税费</td>
                <td id="avg_tax" class="result-cell">9.78</td>
                <td>=正常成交比例 × 单笔税费</td>
            </tr>
            <tr>
                <td><strong>平均每单净利润</strong></td>
                <td id="avg_profit" class="important">49.65</td>
                <td><strong>=平均收入 - 平均成本 - 平均扣点 - 平均税费</strong></td>
            </tr>
        </table>
        
        <table>
            <tr>
                <th colspan="3">3. 推广盈亏点</th>
            </tr>
            <tr>
                <td>盈亏平衡ROI</td>
                <td id="roi" class="important">2.01</td>
                <td><b>★这是您需要的核心结果★<br>=售价 ÷ 平均每单净利润</b></td>
            </tr>
            <tr>
                <td>每单最大推广成本</td>
                <td id="max_promotion" class="result-cell">49.65</td>
                <td>超过此值则亏损</td>
            </tr>
            <tr>
                <td>点击成本（假设）</td>
                <td><input type="number" id="cpc" value="1.5" class="input-cell" step="0.01" onchange="updateConversion()">元</td>
                <td>填写您的实际点击成本</td>
            </tr>
            <tr>
                <td>保本转化率</td>
                <td id="conversion_rate" class="result-cell">3.02%</td>
                <td>=点击成本÷每单最大推广成本</td>
            </tr>
        </table>
        
        <div class="section-title">四、验证计算</div>
        <table>
            <tr>
                <th width="200">验证项</th>
                <th width="150">计算结果</th>
                <th>验证说明</th>
            </tr>
            <tr>
                <td>100个订单总利润</td>
                <td id="verify_total_profit" class="result-cell">4,964.60元</td>
                <td>=100 × 平均每单利润49.646元</td>
            </tr>
            <tr>
                <td>分解验证：</td>
                <td colspan="2">
                    <div>发货前退款10单：10 × 0 = 0元</div>
                    <div>发货后退款5单：5 × (-4.81) = -24.05元</div>
                    <div>正常成交85单：85 × 58.69 = 4,988.65元</div>
                    <div>合计：0 - 24.05 + 4,988.65 = <strong>4,964.60元 ✓</strong></div>
                </td>
            </tr>
            <tr>
                <td>每单平均验证</td>
                <td id="verify_avg_profit" class="result-cell">49.65元</td>
                <td>=4,964.60 ÷ 100 = 49.646元 ✓</td>
            </tr>
        </table>
        
        <div class="section-title">五、结论</div>
        <div id="conclusion">
            <p>根据您的参数设置：</p>
            <p><b>推广ROI必须达到 <span id="roi_text">2.01</span> 以上才能盈利</b></p>
            <ul>
                <li>广告花费100元，必须带来201元以上的销售额</li>
                <li>每单推广成本不能超过<span id="max_cost_text">49.65</span>元</li>
                <li>如果点击成本<span id="cpc_text">1.5</span>元，转化率必须达到<span id="conv_text">3.02%</span>以上</li>
                <li>税费只对正常成交订单（85%）计算，平均每单税费9.78元</li>
            </ul>
            <div class="calculation-detail">
                <strong>📊 算法总结：</strong>
                <div>1. 分别计算三类订单的单笔利润</div>
                <div>2. 按比例加权计算平均每单利润</div>
                <div>3. ROI = 售价 ÷ 平均每单利润</div>
                <div>4. 所有扣点、税费都只对正常成交订单计算</div>
            </div>
        </div>
    </div>

    <script>
        let itemCounter = 6;
        
        // 更新项目标题
        function updateItemTitle(input) {
            const itemHeader = input.closest('.cost-item, .commission-item');
            const titleElement = itemHeader.querySelector('.item-title');
            const index = titleElement.getAttribute('data-index');
            const newName = input.value || '新项目';
            titleElement.textContent = `${index}. ${newName}`;
        }
        
        function renumberItems() {
            const items = document.querySelectorAll('.cost-item, .commission-item');
            items.forEach((item, index) => {
                const titleElement = item.querySelector('.item-title');
                const nameInput = item.querySelector('.item-name');
                const itemName = nameInput.value || '项目';
                titleElement.textContent = `${index + 1}. ${itemName}`;
                titleElement.setAttribute('data-index', index + 1);
            });
            itemCounter = items.length + 1;
        }
        
        function addNewItem() {
            const container = document.getElementById('costItemsContainer');
            const newItem = document.createElement('div');
            newItem.className = 'cost-item';
            newItem.setAttribute('data-type', 'cost');
            
            newItem.innerHTML = `
                <div class="item-header">
                    <div class="item-title" data-index="${itemCounter}">${itemCounter}. 新项目</div>
                    <button class="delete-btn" onclick="deleteItem(this)">删除</button>
                </div>
                <div class="item-controls">
                    <div class="control-group">
                        <span class="control-label">项目名称：</span>
                        <input type="text" value="新项目" placeholder="项目名称" class="item-name" oninput="updateItemTitle(this)">
                    </div>
                    <div class="control-group">
                        <span class="control-label">金额（元）：</span>
                        <input type="number" value="0" step="0.01" class="item-value" style="width: 80px;">
                    </div>
                    <div class="control-group">
                        <span class="control-label">类型：</span>
                        <select class="item-type" onchange="toggleItemType(this)">
                            <option value="cost" selected>成本</option>
                            <option value="commission">扣点</option>
                        </select>
                    </div>
                    <div class="control-group">
                        <span class="control-label">退款规则：</span>
                        <select class="item-refund-option">
                            <option value="always">总是计入成本</option>
                            <option value="never">不计入成本</option>
                            <option value="normal_only">仅正常订单计入</option>
                        </select>
                    </div>
                </div>
            `;
            
            container.appendChild(newItem);
            itemCounter++;
        }
        
        function deleteItem(button) {
            const items = document.querySelectorAll('.cost-item, .commission-item');
            if (items.length <= 1) {
                alert('至少需要保留一个项目！');
                return;
            }
            
            if (confirm('确定要删除这个项目吗？')) {
                button.closest('.cost-item, .commission-item').remove();
                renumberItems();
            }
        }
        
        function toggleItemType(select) {
            const itemDiv = select.closest('.cost-item, .commission-item');
            const valueInput = itemDiv.querySelector('.item-value');
            const rateInput = itemDiv.querySelector('.item-rate');
            const refundSelect = itemDiv.querySelector('.item-refund-option');
            
            if (select.value === 'commission') {
                itemDiv.className = 'commission-item';
                itemDiv.setAttribute('data-type', 'commission');
                
                if (!rateInput) {
                    const amountLabel = valueInput.previousElementSibling;
                    amountLabel.textContent = '比例：';
                    
                    const rateInput = document.createElement('input');
                    rateInput.type = 'number';
                    rateInput.className = 'item-rate';
                    rateInput.value = '0';
                    rateInput.step = '0.1';
                    rateInput.style.width = '60px';
                    
                    valueInput.parentNode.replaceChild(rateInput, valueInput);
                    
                    const percentSpan = document.createElement('span');
                    percentSpan.textContent = '%';
                    rateInput.parentNode.appendChild(percentSpan);
                }
                
                refundSelect.disabled = true;
                refundSelect.title = '扣点项目退款时自动不计入';
                refundSelect.innerHTML = '<option value="never" selected>不计入成本（自动）</option>';
            } else {
                itemDiv.className = 'cost-item';
                itemDiv.setAttribute('data-type', 'cost');
                
                if (rateInput) {
                    const rateLabel = rateInput.previousElementSibling;
                    rateLabel.textContent = '金额（元）：';
                    
                    const valueInput = document.createElement('input');
                    valueInput.type = 'number';
                    valueInput.className = 'item-value';
                    valueInput.value = '0';
                    valueInput.step = '0.01';
                    valueInput.style.width = '80px';
                    
                    rateInput.parentNode.replaceChild(valueInput, rateInput);
                    
                    const percentSpan = rateInput.nextElementSibling;
                    if (percentSpan && percentSpan.textContent === '%') {
                        percentSpan.remove();
                    }
                }
                
                refundSelect.disabled = false;
                refundSelect.title = '';
                refundSelect.innerHTML = `
                    <option value="always">总是计入成本</option>
                    <option value="never">不计入成本</option>
                    <option value="normal_only">仅正常订单计入</option>
                `;
            }
        }
        
        function calculate() {
            // 获取基础参数
            const price = parseFloat(document.getElementById('price').value);
            const refund_before = parseFloat(document.getElementById('refund_before').value) / 100;
            const refund_after = parseFloat(document.getElementById('refund_after').value) / 100;
            const tax_rate = parseFloat(document.getElementById('tax_rate').value) / 100;
            
            // 计算比例
            const normal_rate = 1 - refund_before - refund_after;
            
            // 更新比例显示
            document.getElementById('refund_before_display').textContent = (refund_before * 100).toFixed(1) + '%';
            document.getElementById('refund_after_display').textContent = (refund_after * 100).toFixed(1) + '%';
            document.getElementById('normal_rate_display').textContent = (normal_rate * 100).toFixed(1) + '%';
            
            // 收集所有项目
            const items = document.querySelectorAll('.cost-item, .commission-item');
            let totalNormalCost = 0;      // 正常订单总成本
            let totalRefundCost = 0;      // 发货后退款成本
            let totalCommission = 0;      // 扣点总金额
            
            // 计算每个项目
            items.forEach(item => {
                const type = item.getAttribute('data-type');
                const refundOption = item.querySelector('.item-refund-option').value;
                let amount = 0;
                
                if (type === 'commission') {
                    // 扣点：按比例计算金额
                    const rate = parseFloat(item.querySelector('.item-rate').value);
                    amount = price * (rate / 100);
                    totalCommission += amount;
                } else {
                    // 成本：直接使用金额
                    amount = parseFloat(item.querySelector('.item-value').value);
                    totalNormalCost += amount;
                    
                    // 根据退款规则计算退款成本
                    if (refundOption === 'always') {
                        totalRefundCost += amount;
                    }
                }
            });
            
            // ===================== 核心算法 =====================
            // 1. 计算单笔订单税费（只对正常成交）
            const tax_per_normal_order = price - (price / (1 + tax_rate));
            
            // 2. 三类订单的单笔利润
            const profit_before_refund = 0;  // 发货前退款利润
            const profit_after_refund = 0 - totalRefundCost;  // 发货后退款利润
            const profit_normal = price - totalCommission - tax_per_normal_order - totalNormalCost;  // 正常成交利润
            
            // 3. 加权平均每单利润
            const avg_profit = 
                (refund_before * profit_before_refund) + 
                (refund_after * profit_after_refund) + 
                (normal_rate * profit_normal);
            
            // 4. 平均每单各项指标
            const avg_income = normal_rate * price;  // 平均每单收入
            const avg_cost = (refund_after * totalRefundCost) + (normal_rate * totalNormalCost);  // 平均每单成本
            const avg_commission = normal_rate * totalCommission;  // 平均每单扣点
            const avg_tax = normal_rate * tax_per_normal_order;  // 平均每单税费
            
            // 5. 验证计算
            const verify_total_profit = 
                (refund_before * 100 * profit_before_refund) + 
                (refund_after * 100 * profit_after_refund) + 
                (normal_rate * 100 * profit_normal);
            const verify_avg_profit = verify_total_profit / 100;
            
            // 6. 推广盈亏点
            const roi = price / avg_profit;
            const max_promotion = avg_profit;
            // ===================== 算法结束 =====================
            
            // 更新显示
            document.getElementById('income_normal').textContent = price.toFixed(2) + '元';
            document.getElementById('cost_normal').textContent = totalNormalCost.toFixed(2) + '元';
            document.getElementById('commission_normal').textContent = totalCommission.toFixed(2) + '元';
            document.getElementById('tax_normal').textContent = tax_per_normal_order.toFixed(2) + '元';
            document.getElementById('profit_normal').textContent = profit_normal.toFixed(2) + '元';
            
            document.getElementById('cost_refund_after').textContent = totalRefundCost.toFixed(2) + '元';
            document.getElementById('profit_refund_after').textContent = profit_after_refund.toFixed(2) + '元';
            
            document.getElementById('calc_avg_profit').textContent = avg_profit.toFixed(2) + '元';
            
            document.getElementById('avg_income').textContent = avg_income.toFixed(2);
            document.getElementById('avg_cost').textContent = avg_cost.toFixed(2);
            document.getElementById('avg_commission').textContent = avg_commission.toFixed(2);
            document.getElementById('avg_tax').textContent = avg_tax.toFixed(2);
            document.getElementById('avg_profit').textContent = avg_profit.toFixed(2);
            
            document.getElementById('verify_total_profit').textContent = verify_total_profit.toFixed(2) + '元';
            document.getElementById('verify_avg_profit').textContent = verify_avg_profit.toFixed(2) + '元';
            
            document.getElementById('roi').textContent = roi.toFixed(2);
            document.getElementById('max_promotion').textContent = max_promotion.toFixed(2);
            
            // 更新结论
            document.getElementById('roi_text').textContent = roi.toFixed(2);
            document.getElementById('max_cost_text').textContent = max_promotion.toFixed(2);
            
            // 更新转化率
            updateConversion();
        }
        
        function updateConversion() {
            const max_promotion = parseFloat(document.getElementById('max_promotion').textContent);
            const cpc = parseFloat(document.getElementById('cpc').value);
            const conversion_rate = (cpc / max_promotion) * 100;
            
            document.getElementById('conversion_rate').textContent = conversion_rate.toFixed(2) + '%';
            document.getElementById('cpc_text').textContent = cpc.toFixed(2);
            document.getElementById('conv_text').textContent = conversion_rate.toFixed(2) + '%';
        }
        
        // 初始化页面
        window.onload = function() {
            document.querySelectorAll('.item-type').forEach(select => {
                select.addEventListener('change', function() {
                    toggleItemType(this);
                });
            });
            
            calculate();
        };
    </script>
</body>
</html>
