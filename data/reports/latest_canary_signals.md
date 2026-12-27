# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T07:37:31.453236+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.013` n `13`; crypto_alt avg `0.0122` n `240`; crypto_major avg `0.1174` n `8`; equity avg `0.0021` n `206`; fx avg `-0.0005` n `6`; index avg `0.0031` n `27`; metal avg `0.0015` n `21`; unknown avg `1.7047` n `1371`
- 1h: commodity avg `-0.0177` n `13`; crypto_alt avg `0.0673` n `240`; crypto_major avg `0.3595` n `8`; equity avg `0.0466` n `206`; fx avg `-0.0068` n `6`; index avg `0.0082` n `27`; metal avg `0.0068` n `21`; unknown avg `2.7063` n `1347`
- 4h: commodity avg `-0.0227` n `13`; crypto_alt avg `0.3685` n `240`; crypto_major avg `0.4469` n `8`; equity avg `0.1035` n `206`; fx avg `0.0144` n `6`; index avg `0.0127` n `27`; metal avg `0.0266` n `21`; unknown avg `137.9345` n `1193`
- 24h: commodity avg `-0.1036` n `13`; crypto_alt avg `-0.0877` n `240`; crypto_major avg `0.7438` n `8`; equity avg `0.5129` n `203`; fx avg `-0.0237` n `6`; index avg `0.0148` n `27`; metal avg `0.0659` n `21`; unknown avg `160.6795` n `1013`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
