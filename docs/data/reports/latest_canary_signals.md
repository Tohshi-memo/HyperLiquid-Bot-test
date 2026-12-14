# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T02:52:37.756747+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0423` n `13`; crypto_alt avg `-0.0508` n `240`; crypto_major avg `-0.1049` n `8`; equity avg `-0.0423` n `169`; fx avg `-0.0099` n `6`; index avg `-0.0045` n `27`; metal avg `-0.0728` n `21`; unknown avg `-0.0115` n `1277`
- 1h: commodity avg `0.0197` n `13`; crypto_alt avg `0.8211` n `240`; crypto_major avg `0.8658` n `8`; equity avg `0.334` n `169`; fx avg `0.0143` n `6`; index avg `0.0246` n `27`; metal avg `0.0183` n `21`; unknown avg `4.0086` n `1261`
- 4h: commodity avg `0.2063` n `13`; crypto_alt avg `0.963` n `240`; crypto_major avg `0.1759` n `8`; equity avg `-0.2621` n `169`; fx avg `-0.1044` n `6`; index avg `0.0036` n `27`; metal avg `-0.2198` n `21`; unknown avg `167.2249` n `1227`
- 24h: commodity avg `0.1698` n `13`; crypto_alt avg `0.2728` n `240`; crypto_major avg `0.5656` n `8`; equity avg `-0.1182` n `169`; fx avg `-0.0779` n `6`; index avg `0.0348` n `27`; metal avg `-0.1975` n `21`; unknown avg `0.1957` n `1036`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1553`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1427`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1242`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
