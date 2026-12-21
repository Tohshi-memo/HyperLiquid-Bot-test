# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T10:07:33.587483+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0112` n `13`; crypto_alt avg `-0.1355` n `240`; crypto_major avg `-0.1481` n `8`; equity avg `-0.0395` n `170`; fx avg `0.0067` n `6`; index avg `-0.0181` n `27`; metal avg `-0.0187` n `21`; unknown avg `0.0401` n `1271`
- 1h: commodity avg `0.0606` n `13`; crypto_alt avg `-0.1352` n `240`; crypto_major avg `0.0493` n `8`; equity avg `0.1037` n `170`; fx avg `0.0116` n `6`; index avg `0.0076` n `27`; metal avg `0.04` n `21`; unknown avg `0.0613` n `1269`
- 4h: commodity avg `-0.1704` n `13`; crypto_alt avg `-1.0971` n `240`; crypto_major avg `-0.9059` n `8`; equity avg `0.2206` n `170`; fx avg `-0.0095` n `6`; index avg `0.0059` n `27`; metal avg `-0.1084` n `21`; unknown avg `-0.4102` n `1043`
- 24h: commodity avg `-0.18` n `13`; crypto_alt avg `-2.7732` n `240`; crypto_major avg `-2.1658` n `8`; equity avg `1.458` n `170`; fx avg `-0.1135` n `6`; index avg `0.1113` n `27`; metal avg `-0.0178` n `21`; unknown avg `1.0251` n `883`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0677`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0638`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.058`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0571`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0554`, n `668`, weak_sample_signal
