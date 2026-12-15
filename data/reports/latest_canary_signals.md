# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T18:37:49.091530+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0846` n `13`; crypto_alt avg `-0.3263` n `240`; crypto_major avg `-0.5841` n `8`; equity avg `-0.2291` n `169`; fx avg `-0.0105` n `6`; index avg `-0.0361` n `27`; metal avg `-0.0289` n `21`; unknown avg `0.1575` n `1278`
- 1h: commodity avg `-0.0766` n `13`; crypto_alt avg `0.9836` n `240`; crypto_major avg `1.2753` n `8`; equity avg `0.0423` n `169`; fx avg `0.0245` n `6`; index avg `0.0159` n `27`; metal avg `0.0915` n `21`; unknown avg `0.665` n `1264`
- 4h: commodity avg `-0.3434` n `13`; crypto_alt avg `-0.018` n `240`; crypto_major avg `0.8423` n `8`; equity avg `-0.4867` n `169`; fx avg `0.048` n `6`; index avg `-0.1233` n `27`; metal avg `0.2211` n `21`; unknown avg `29.5548` n `1252`
- 24h: commodity avg `-0.6737` n `13`; crypto_alt avg `-2.1374` n `240`; crypto_major avg `-1.6523` n `8`; equity avg `-0.9949` n `169`; fx avg `0.2689` n `6`; index avg `-0.2348` n `27`; metal avg `0.4317` n `21`; unknown avg `33.0967` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1525`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1404`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.124`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1151`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
