# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T14:37:26.269304+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0165` n `13`; crypto_alt avg `-0.0205` n `240`; crypto_major avg `0.1098` n `8`; equity avg `0.0407` n `169`; fx avg `-0.0046` n `6`; index avg `-0.006` n `27`; metal avg `0.0043` n `21`; unknown avg `0.5188` n `1271`
- 1h: commodity avg `0.0266` n `13`; crypto_alt avg `-0.0962` n `240`; crypto_major avg `0.0767` n `8`; equity avg `0.0499` n `169`; fx avg `-0.008` n `6`; index avg `-0.0126` n `27`; metal avg `-0.0143` n `21`; unknown avg `1.4047` n `1261`
- 4h: commodity avg `0.0199` n `13`; crypto_alt avg `0.0445` n `240`; crypto_major avg `0.2123` n `8`; equity avg `0.0406` n `169`; fx avg `0.0013` n `6`; index avg `-0.0057` n `27`; metal avg `0.0104` n `21`; unknown avg `190.4448` n `1216`
- 24h: commodity avg `0.0356` n `13`; crypto_alt avg `0.4993` n `240`; crypto_major avg `0.0731` n `8`; equity avg `0.1344` n `169`; fx avg `0.0061` n `6`; index avg `0.006` n `27`; metal avg `0.0201` n `21`; unknown avg `2.6155` n `1097`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1534`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1486`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1359`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1059`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
