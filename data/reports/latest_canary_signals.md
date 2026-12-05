# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T04:42:51.982921+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.08` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0182` n `13`; crypto_alt avg `0.2776` n `240`; crypto_major avg `0.2717` n `8`; equity avg `-0.0404` n `169`; fx avg `-0.0136` n `6`; index avg `-0.0103` n `27`; metal avg `-0.0097` n `21`; unknown avg `-0.1649` n `1268`
- 1h: commodity avg `-0.0349` n `13`; crypto_alt avg `0.5532` n `240`; crypto_major avg `0.6253` n `8`; equity avg `-0.1701` n `169`; fx avg `-0.0424` n `6`; index avg `-0.026` n `27`; metal avg `-0.0259` n `21`; unknown avg `18.9851` n `1240`
- 4h: commodity avg `-0.0536` n `13`; crypto_alt avg `1.4268` n `240`; crypto_major avg `-0.0804` n `8`; equity avg `0.7221` n `169`; fx avg `0.0105` n `6`; index avg `0.0777` n `27`; metal avg `0.0688` n `21`; unknown avg `39.8885` n `1240`
- 24h: commodity avg `-0.7976` n `13`; crypto_alt avg `-11.2427` n `240`; crypto_major avg `-11.7648` n `8`; equity avg `-2.3393` n `169`; fx avg `0.051` n `6`; index avg `-0.2529` n `27`; metal avg `0.7513` n `21`; unknown avg `-0.935` n `1013`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1002`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0986`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
