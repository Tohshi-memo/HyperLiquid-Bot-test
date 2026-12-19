# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T21:52:45.128297+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0013` n `13`; crypto_alt avg `0.3616` n `240`; crypto_major avg `0.2178` n `8`; equity avg `0.0243` n `170`; fx avg `0.0007` n `6`; index avg `-0.0001` n `27`; metal avg `0.002` n `21`; unknown avg `1.1408` n `1288`
- 1h: commodity avg `0.0135` n `13`; crypto_alt avg `0.7005` n `240`; crypto_major avg `0.4944` n `8`; equity avg `0.0379` n `170`; fx avg `0.002` n `6`; index avg `0.0013` n `27`; metal avg `0.0058` n `21`; unknown avg `-0.0622` n `1150`
- 4h: commodity avg `0.0168` n `13`; crypto_alt avg `0.8109` n `240`; crypto_major avg `1.164` n `8`; equity avg `0.1156` n `170`; fx avg `0.0076` n `6`; index avg `0.0133` n `27`; metal avg `0.0188` n `21`; unknown avg `4.5254` n `1096`
- 24h: commodity avg `-0.0996` n `13`; crypto_alt avg `2.179` n `240`; crypto_major avg `2.9963` n `8`; equity avg `0.4422` n `170`; fx avg `0.0569` n `6`; index avg `0.015` n `27`; metal avg `0.0222` n `21`; unknown avg `25.9643` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0625`, n `668`, weak_sample_signal
