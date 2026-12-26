# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T06:22:30.960570+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.4653` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0012` n `13`; crypto_alt avg `0.1487` n `240`; crypto_major avg `0.0149` n `8`; equity avg `0.0144` n `198`; fx avg `0.0` n `6`; index avg `-0.0077` n `27`; metal avg `-0.0018` n `21`; unknown avg `0.1269` n `1340`
- 1h: commodity avg `0.0094` n `13`; crypto_alt avg `0.2993` n `240`; crypto_major avg `0.1554` n `8`; equity avg `0.0372` n `198`; fx avg `-0.0102` n `6`; index avg `-0.0025` n `27`; metal avg `-0.0025` n `21`; unknown avg `-0.26` n `1338`
- 4h: commodity avg `-0.0037` n `13`; crypto_alt avg `-0.6051` n `240`; crypto_major avg `-1.482` n `8`; equity avg `-0.1407` n `198`; fx avg `-0.0011` n `6`; index avg `-0.0167` n `27`; metal avg `-0.0264` n `21`; unknown avg `4.0468` n `1318`
- 24h: commodity avg `0.1064` n `13`; crypto_alt avg `-0.4482` n `240`; crypto_major avg `-1.6661` n `8`; equity avg `-0.3314` n `198`; fx avg `0.0028` n `6`; index avg `-0.0419` n `27`; metal avg `0.0325` n `21`; unknown avg `7.5856` n `1064`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1178`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0906`, n `669`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0888`, n `669`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0886`, n `669`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.085`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0806`, n `669`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0744`, n `669`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0742`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0728`, n `669`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0668`, n `669`, weak_sample_signal
