# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T23:22:26.956087+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.246` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0009` n `13`; crypto_alt avg `-0.1686` n `240`; crypto_major avg `-0.3202` n `8`; equity avg `-0.043` n `169`; fx avg `0.0025` n `6`; index avg `-0.0612` n `27`; metal avg `-0.0166` n `21`; unknown avg `-0.1736` n `1269`
- 1h: commodity avg `-0.0031` n `13`; crypto_alt avg `-0.9967` n `240`; crypto_major avg `-1.3381` n `8`; equity avg `-0.4255` n `169`; fx avg `0.0316` n `6`; index avg `-0.0921` n `27`; metal avg `-0.0484` n `21`; unknown avg `3.4616` n `1241`
- 4h: commodity avg `0.017` n `13`; crypto_alt avg `0.844` n `240`; crypto_major avg `0.0551` n `8`; equity avg `-0.2274` n `169`; fx avg `0.0493` n `6`; index avg `-0.0973` n `27`; metal avg `-0.0159` n `21`; unknown avg `6.1779` n `1185`
- 24h: commodity avg `0.0254` n `13`; crypto_alt avg `0.4341` n `240`; crypto_major avg `-2.5976` n `8`; equity avg `0.1879` n `169`; fx avg `0.0886` n `6`; index avg `-0.0423` n `27`; metal avg `0.0829` n `21`; unknown avg `248.5301` n `1050`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1188`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
