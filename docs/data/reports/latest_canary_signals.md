# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T06:37:31.612111+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.4789` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.012` n `13`; crypto_alt avg `-0.0115` n `240`; crypto_major avg `-0.0121` n `8`; equity avg `-0.0037` n `198`; fx avg `0.0` n `6`; index avg `0.0007` n `27`; metal avg `-0.0018` n `21`; unknown avg `-0.2375` n `1372`
- 1h: commodity avg `-0.0116` n `13`; crypto_alt avg `0.1899` n `240`; crypto_major avg `0.0512` n `8`; equity avg `0.0196` n `198`; fx avg `-0.0095` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0037` n `21`; unknown avg `-0.3756` n `1338`
- 4h: commodity avg `-0.0161` n `13`; crypto_alt avg `-0.5889` n `240`; crypto_major avg `-1.495` n `8`; equity avg `-0.1167` n `198`; fx avg `-0.0073` n `6`; index avg `-0.0161` n `27`; metal avg `-0.0277` n `21`; unknown avg `4.258` n `1318`
- 24h: commodity avg `0.0883` n `13`; crypto_alt avg `-0.465` n `240`; crypto_major avg `-1.7136` n `8`; equity avg `-0.3362` n `198`; fx avg `0.0038` n `6`; index avg `-0.042` n `27`; metal avg `0.0291` n `21`; unknown avg `158.3302` n `1066`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.118`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0906`, n `669`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0889`, n `669`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0887`, n `669`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.085`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0801`, n `669`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0746`, n `669`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0742`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0728`, n `669`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0668`, n `669`, weak_sample_signal
