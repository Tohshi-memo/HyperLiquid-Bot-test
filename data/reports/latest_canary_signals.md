# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T01:37:29.576417+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0345` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0021` n `13`; crypto_alt avg `-0.0902` n `240`; crypto_major avg `-0.0316` n `8`; equity avg `-0.2385` n `168`; fx avg `0.0065` n `6`; index avg `-0.038` n `27`; metal avg `0.0201` n `21`; unknown avg `7.0624` n `1264`
- 1h: commodity avg `0.1071` n `13`; crypto_alt avg `-0.0935` n `240`; crypto_major avg `-0.1223` n `8`; equity avg `-0.1916` n `168`; fx avg `-0.0005` n `6`; index avg `-0.0244` n `27`; metal avg `-0.0231` n `21`; unknown avg `8.9614` n `1260`
- 4h: commodity avg `0.0665` n `13`; crypto_alt avg `-1.2658` n `240`; crypto_major avg `-1.0174` n `8`; equity avg `-0.6385` n `168`; fx avg `-0.0254` n `6`; index avg `0.0171` n `27`; metal avg `-0.2043` n `21`; unknown avg `-0.2478` n `1224`
- 24h: commodity avg `1.3735` n `13`; crypto_alt avg `0.1851` n `240`; crypto_major avg `0.3225` n `8`; equity avg `1.9251` n `168`; fx avg `0.064` n `6`; index avg `0.23` n `27`; metal avg `-0.0124` n `21`; unknown avg `7.6981` n `1100`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `0.0564`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0548`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0515`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0508`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0503`, n `668`, weak_sample_signal
