# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T04:37:30.223531+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0122` n `13`; crypto_alt avg `0.0727` n `240`; crypto_major avg `0.1587` n `8`; equity avg `-0.0158` n `169`; fx avg `0.0221` n `6`; index avg `-0.0159` n `27`; metal avg `0.0165` n `21`; unknown avg `0.2493` n `1275`
- 1h: commodity avg `0.0498` n `13`; crypto_alt avg `0.2089` n `240`; crypto_major avg `0.1275` n `8`; equity avg `-0.0387` n `169`; fx avg `0.0527` n `6`; index avg `-0.0135` n `27`; metal avg `-0.0152` n `21`; unknown avg `0.273` n `1247`
- 4h: commodity avg `0.1363` n `13`; crypto_alt avg `0.3977` n `240`; crypto_major avg `-0.3962` n `8`; equity avg `-0.5539` n `169`; fx avg `0.0069` n `6`; index avg `-0.0469` n `27`; metal avg `-0.375` n `21`; unknown avg `3.2647` n `1239`
- 24h: commodity avg `0.2199` n `13`; crypto_alt avg `0.2221` n `240`; crypto_major avg `-0.3695` n `8`; equity avg `-0.5992` n `169`; fx avg `-0.0037` n `6`; index avg `-0.0186` n `27`; metal avg `-0.3262` n `21`; unknown avg `193.2055` n `1036`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1592`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1369`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1195`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
