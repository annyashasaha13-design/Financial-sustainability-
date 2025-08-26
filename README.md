<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Indian Financial Crisis Sustainability Analysis</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #1e3c72, #2a5298);
            color: #333;
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.95);
            border-radius: 15px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            backdrop-filter: blur(10px);
            overflow: hidden;
        }
        
        .header {
            background: linear-gradient(135deg, #ff6b6b, #ee5a24);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }
        
        .header::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 1px, transparent 1px);
            background-size: 30px 30px;
            animation: float 20s ease-in-out infinite;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(180deg); }
        }
        
        .header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            position: relative;
            z-index: 2;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }
        
        .header p {
            font-size: 1.1rem;
            opacity: 0.9;
            position: relative;
            z-index: 2;
        }
        
        .tabs {
            display: flex;
            background: #f8f9fa;
            border-bottom: 1px solid #dee2e6;
            overflow-x: auto;
        }
        
        .tab {
            padding: 15px 25px;
            cursor: pointer;
            background: transparent;
            border: none;
            font-size: 14px;
            font-weight: 600;
            color: #495057;
            transition: all 0.3s ease;
            border-bottom: 3px solid transparent;
            white-space: nowrap;
        }
        
        .tab:hover {
            background: rgba(0,123,255,0.1);
            color: #007bff;
        }
        
        .tab.active {
            background: white;
            color: #007bff;
            border-bottom-color: #007bff;
        }
        
        .tab-content {
            display: none;
            padding: 0;
        }
        
        .tab-content.active {
            display: block;
        }
        
        .table-container {
            overflow-x: auto;
            max-height: 600px;
            border: 1px solid #dee2e6;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 12px;
            background: white;
        }
        
        th {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            padding: 12px 8px;
            text-align: center;
            font-weight: 600;
            position: sticky;
            top: 0;
            z-index: 10;
            border: 1px solid rgba(255,255,255,0.2);
            font-size: 11px;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.3);
        }
        
        td {
            padding: 10px 8px;
            text-align: center;
            border: 1px solid #dee2e6;
            transition: all 0.2s ease;
        }
        
        tr:nth-child(even) {
            background: rgba(0,123,255,0.05);
        }
        
        tr:hover {
            background: rgba(0,123,255,0.1);
            transform: scale(1.01);
        }
        
        .metric-positive {
            background: rgba(40, 167, 69, 0.1);
            color: #155724;
            font-weight: 600;
        }
        
        .metric-negative {
            background: rgba(220, 53, 69, 0.1);
            color: #721c24;
            font-weight: 600;
        }
        
        .metric-neutral {
            background: rgba(255, 193, 7, 0.1);
            color: #856404;
            font-weight: 600;
        }
        
        .summary-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            padding: 20px;
            background: #f8f9fa;
        }
        
        .summary-card {
            background: white;
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
            border-left: 4px solid #007bff;
        }
        
        .summary-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 25px rgba(0,0,0,0.15);
        }
        
        .summary-card h3 {
            color: #495057;
            margin-bottom: 10px;
            font-size: 14px;
        }
        
        .summary-card .value {
            font-size: 24px;
            font-weight: bold;
            color: #007bff;
            margin-bottom: 5px;
        }
        
        .summary-card .change {
            font-size: 12px;
            color: #6c757d;
        }
        
        .footer {
            background: #343a40;
            color: white;
            padding: 20px;
            text-align: center;
            font-size: 12px;
        }
        
        .export-btn {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: linear-gradient(135deg, #28a745, #20c997);
            color: white;
            border: none;
            padding: 15px 25px;
            border-radius: 50px;
            cursor: pointer;
            font-weight: 600;
            box-shadow: 0 4px 15px rgba(40, 167, 69, 0.4);
            transition: all 0.3s ease;
        }
        
        .export-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(40, 167, 69, 0.6);
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 2rem;
            }
            
            .tabs {
                flex-wrap: wrap;
            }
            
            .tab {
                flex: 1;
                min-width: 120px;
            }
            
            table {
                font-size: 10px;
            }
            
            th, td {
                padding: 8px 4px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🇮🇳 Indian Financial Crisis Sustainability Analysis</h1>
            <p>Comprehensive Assessment of India's Financial Resilience & Crisis Management Framework</p>
        </div>
        
        <div class="summary-cards">
            <div class="summary-card">
                <h3>Current GDP Growth</h3>
                <div class="value">6.7%</div>
                <div class="change">↑ 0.3% vs. previous quarter</div>
            </div>
            <div class="summary-card">
                <h3>Fiscal Deficit</h3>
                <div class="value">5.8%</div>
                <div class="change">of GDP (FY 2024-25)</div>
            </div>
            <div class="summary-card">
                <h3>Foreign Reserves</h3>
                <div class="value">$648B</div>
                <div class="change">↑ $12B vs. last month</div>
            </div>
            <div class="summary-card">
                <h3>Banking Sector NPA</h3>
                <div class="value">3.2%</div>
                <div class="change">↓ 0.4% year-on-year</div>
            </div>
        </div>
        
        <div class="tabs">
            <button class="tab active" onclick="showTab(0)">Key Indicators</button>
            <button class="tab" onclick="showTab(1)">Historical Crises</button>
            <button class="tab" onclick="showTab(2)">Banking Sector</button>
            <button class="tab" onclick="showTab(3)">External Sector</button>
            <button class="tab" onclick="showTab(4)">Risk Assessment</button>
            <button class="tab" onclick="showTab(5)">Policy Framework</button>
        </div>
        
        <div id="tab-0" class="tab-content active">
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>Indicator</th>
                            <th>Current Value (2025)</th>
                            <th>2024</th>
                            <th>2023</th>
                            <th>2022</th>
                            <th>Threshold Level</th>
                            <th>Status</th>
                            <th>Trend</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td><strong>GDP Growth Rate (%)</strong></td>
                            <td>6.7</td>
                            <td>7.2</td>
                            <td>6.1</td>
                            <td>8.7</td>
                            <td>>6.0</td>
                            <td class="metric-positive">Healthy</td>
                            <td>↗️</td>
                        </tr>
                        <tr>
                            <td><strong>Inflation Rate (CPI %)</strong></td>
                            <td>4.2</td>
                            <td>5.4</td>
                            <td>6.7</td>
                            <td>6.8</td>
                            <td>2-6</td>
                            <td class="metric-positive">Within Target</td>
                            <td>↘️</td>
                        </tr>
                        <tr>
                            <td><strong>Fiscal Deficit (% GDP)</strong></td>
                            <td>5.8</td>
                            <td>5.9</td>
                            <td>6.4</td>
                            <td>6.7</td>
                            <td><4.5</td>
                            <td class="metric-negative">High</td>
                            <td>↘️</td>
                        </tr>
                        <tr>
                            <td><strong>Current Account Deficit (% GDP)</strong></td>
                            <td>-1.2</td>
                            <td>-2.0</td>
                            <td>-2.8</td>
                            <td>-2.4</td>
                            <td><-3.0</td>
                            <td class="metric-positive">Manageable</td>
                            <td>↗️</td>
                        </tr>
                        <tr>
                            <td><strong>Foreign Exchange Reserves ($B)</strong></td>
                            <td>648</td>
                            <td>636</td>
                            <td>562</td>
                            <td>606</td>
                            <td>>500</td>
                            <td class="metric-positive">Strong</td>
                            <td>↗️</td>
                        </tr>
                        <tr>
                            <td><strong>External Debt (% GDP)</strong></td>
                            <td>19.8</td>
                            <td>20.1</td>
                            <td>21.2</td>
                            <td>20.6</td>
                            <td><25.0</td>
                            <td class="metric-positive">Safe</td>
                            <td>↘️</td>
                        </tr>
                        <tr>
                            <td><strong>Banking Sector CRAR (%)</strong></td>
                            <td>16.8</td>
                            <td>16.3</td>
                            <td>15.9</td>
                            <td>16.0</td>
                            <td>>11.5</td>
                            <td class="metric-positive">Well Capitalized</td>
                            <td>↗️</td>
                        </tr>
                        <tr>
                            <td><strong>NPAs (% of Advances)</strong></td>
                            <td>3.2</td>
                            <td>3.6</td>
                            <td>4.1</td>
                            <td>5.0</td>
                            <td><5.0</td>
                            <td class="metric-positive">Improving</td>
                            <td>↘️</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
        
        <div id="tab-1" class="tab-content">
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>Crisis Period</th>
                            <th>Type</th>
                            <th>Key Triggers</th>
                            <th>GDP Impact (%)</th>
                            <th>Duration (Months)</th>
                            <th>Recovery Measures</th>
                            <th>Lessons Learned</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td><strong>1991 BoP Crisis</strong></td>
                            <td>Balance of Payments</td>
                            <td>Gulf War, Fiscal Deficit, Low Reserves</td>
                            <td>-1.3</td>
                            <td>18</td>
                            <td>IMF Bailout, Structural Reforms</td>
                            <td>Need for Forex Reserves Buffer</td>
                        </tr>
                        <tr>
                            <td><strong>1997-98 Asian Crisis</strong></td>
                            <td>Contagion</td>
                            <td>Regional Currency Crisis</td>
                            <td>-0.8</td>
                            <td>12</td>
                            <td>Capital Controls, Monetary Policy</td>
                            <td>Importance of Capital Account Management</td>
                        </tr>
                        <tr>
                            <td><strong>2008 Global Crisis</strong></td>
                            <td>Financial</td>
                            <td>Global Financial Meltdown</td>
                            <td>-2.1</td>
                            <td>15</td>
                            <td>Fiscal Stimulus, Monetary Easing</td>
                            <td>Coordinated Policy Response</td>
                        </tr>
                        <tr>
                            <td><strong>2013 Taper Tantrum</strong></td>
                            <td>Currency</td>
                            <td>Fed Policy Uncertainty</td>
                            <td>-0.4</td>
                            <td>8</td>
                            <td>Interest Rate Hikes, FDI Measures</td>
                            <td>Managing External Vulnerabilities</td>
                        </tr>
                        <tr>
                            <td><strong>2020 COVID-19</strong></td>
                            <td>Pandemic/Economic</td>
                            <td>Lockdowns, Global Recession</td>
                            <td>-6.6</td>
                            <td>12</td>
                            <td>Massive Stimulus, Emergency Measures</td>
                            <td>Healthcare-Economy Balance</td>
                        </tr>
                        <tr>
                            <td><strong>2023 Banking Stress</strong></td>
                            <td>Financial</td>
                            <td>Global Bank Failures, Contagion Risk</td>
                            <td>-0.2</td>
                            <td>6</td>
                            <td>Enhanced Supervision, Liquidity Support</td>
                            <td>Robust Banking Regulation Benefits</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
        
        <div id="tab-2" class="tab-content">
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>Bank Category</th>
                            <th>CRAR (%)</th>
                            <th>NPA Ratio (%)</th>
                            <th>Provision Coverage (%)</th>
                            <th>RoA (%)</th>
                            <th>RoE (%)</th>
                            <th>Credit Growth (%)</th>
                            <th>Risk Level</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td><strong>Public Sector Banks</strong></td>
                            <td>15.2</td>
                            <td>4.1</td>
                            <td>85.4</td>
                            <td>0.8</td>
                            <td>9.2</td>
                            <td>8.5</td>
                            <td class="metric-neutral">Moderate</td>
                        </tr>
                        <tr>
                            <td><strong>Private Sector Banks</strong></td>
                            <td>18.9</td>
                            <td>2.1</td>
                            <td>92.1</td>
                            <td>1.4</td>
                            <td>14.8</td>
                            <td>12.3</td>
                            <td class="metric-positive">Low</td>
                        </tr>
                        <tr>
                            <td><strong>Foreign Banks</strong></td>
                            <td>22.3</td>
                            <td>1.8</td>
                            <td>95.2</td>
                            <td>1.6</td>
                            <td>16.2</td>
                            <td>9.8</td>
                            <td class="metric-positive">Low</td>
                        </tr>
                        <tr>
                            <td><strong>Regional Rural Banks</strong></td>
                            <td>13.8</td>
                            <td>6.2</td>
                            <td>78.6</td>
                            <td>0.6</td>
                            <td>7.4</td>
                            <td>6.9</td>
                            <td class="metric-negative">High</td>
                        </tr>
                        <tr>
                            <td><strong>Cooperative Banks</strong></td>
                            <td>12.4</td>
                            <td>7.8</td>
                            <td>71.3</td>
                            <td>0.4</td>
                            <td>5.8</td>
                            <td>5.2</td>
                            <td class="metric-negative">High</td>
                        </tr>
                        <tr>
                            <td><strong>NBFCs</strong></td>
                            <td>19.8</td>
                            <td>3.8</td>
                            <td>88.7</td>
                            <td>1.2</td>
                            <td>11.6</td>
                            <td>15.4</td>
                            <td class="metric-neutral">Moderate</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
        
        <div id="ta
