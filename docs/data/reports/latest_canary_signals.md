# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T01:52:32.265662+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.91` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `-2.249` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.1893` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.0703` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.6324` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0139` n `13`; crypto_alt avg `-0.291` n `240`; crypto_major avg `-0.1608` n `8`; equity avg `0.037` n `188`; fx avg `0.0013` n `6`; index avg `0.0016` n `27`; metal avg `0.0743` n `21`; unknown avg `0.6065` n `1370`
- 1h: commodity avg `-0.0564` n `13`; crypto_alt avg `-0.6174` n `240`; crypto_major avg `-0.694` n `8`; equity avg `-0.6373` n `188`; fx avg `0.0108` n `6`; index avg `-0.0969` n `27`; metal avg `-0.0309` n `21`; unknown avg `0.4314` n `1350`
- 4h: commodity avg `-0.1447` n `13`; crypto_alt avg `-1.5846` n `240`; crypto_major avg `-2.215` n `8`; equity avg `-0.5826` n `188`; fx avg `-0.0014` n `6`; index avg `-0.0257` n `27`; metal avg `0.034` n `21`; unknown avg `0.8726` n `1332`
- 24h: commodity avg `0.6378` n `13`; crypto_alt avg `1.2028` n `240`; crypto_major avg `2.6784` n `8`; equity avg `-2.5482` n `188`; fx avg `0.058` n `6`; index avg `-0.1746` n `27`; metal avg `-0.1672` n `21`; unknown avg `4.6478` n `1020`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1424`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1174`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0683`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0572`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `0.0546`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0535`, n `668`, weak_sample_signal
