# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T11:07:40.868264+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0042` n `13`; crypto_alt avg `-0.0363` n `240`; crypto_major avg `0.1184` n `8`; equity avg `-0.0158` n `206`; fx avg `-0.0029` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0008` n `21`; unknown avg `0.091` n `1349`
- 1h: commodity avg `0.0049` n `13`; crypto_alt avg `0.0109` n `240`; crypto_major avg `0.2557` n `8`; equity avg `-0.0611` n `206`; fx avg `0.0001` n `6`; index avg `0.0055` n `27`; metal avg `0.0027` n `21`; unknown avg `-0.3268` n `1349`
- 4h: commodity avg `-0.0126` n `13`; crypto_alt avg `0.1687` n `240`; crypto_major avg `0.2733` n `8`; equity avg `-0.0646` n `206`; fx avg `0.0032` n `6`; index avg `0.0133` n `27`; metal avg `0.0185` n `21`; unknown avg `1.3883` n `1299`
- 24h: commodity avg `-0.062` n `13`; crypto_alt avg `0.1112` n `240`; crypto_major avg `0.1739` n `8`; equity avg `0.4357` n `203`; fx avg `-0.0151` n `6`; index avg `0.0111` n `27`; metal avg `0.0511` n `21`; unknown avg `154.9415` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
