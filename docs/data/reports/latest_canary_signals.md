# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T00:52:32.715367+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- polymarket_volume_spike: score `2.67` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.1019` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0348` n `13`; crypto_alt avg `-0.1698` n `240`; crypto_major avg `-0.1832` n `8`; equity avg `-0.1135` n `206`; fx avg `0.0223` n `6`; index avg `-0.0063` n `27`; metal avg `-0.0121` n `21`; unknown avg `0.2926` n `1367`
- 1h: commodity avg `-0.1385` n `13`; crypto_alt avg `-0.3731` n `240`; crypto_major avg `-0.2396` n `8`; equity avg `-0.1638` n `206`; fx avg `0.0487` n `6`; index avg `-0.0077` n `27`; metal avg `-0.0227` n `21`; unknown avg `0.5816` n `1329`
- 4h: commodity avg `-0.5099` n `13`; crypto_alt avg `-1.3737` n `240`; crypto_major avg `-1.1591` n `8`; equity avg `-0.3623` n `206`; fx avg `0.0382` n `6`; index avg `-0.0572` n `27`; metal avg `-0.2264` n `21`; unknown avg `0.5459` n `1209`
- 24h: commodity avg `-0.5339` n `13`; crypto_alt avg `-1.439` n `240`; crypto_major avg `-0.7143` n `8`; equity avg `-0.3016` n `206`; fx avg `0.0425` n `6`; index avg `-0.0427` n `27`; metal avg `-0.1181` n `21`; unknown avg `171.2777` n `1007`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1399`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1357`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1306`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1263`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
