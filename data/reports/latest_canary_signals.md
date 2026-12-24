# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T21:07:29.295116+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.023` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.9506` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0131` n `13`; crypto_alt avg `0.0696` n `240`; crypto_major avg `0.0685` n `8`; equity avg `0.0098` n `198`; fx avg `0.0001` n `6`; index avg `0.0071` n `27`; metal avg `0.0053` n `21`; unknown avg `136.574` n `1208`
- 1h: commodity avg `-0.0151` n `13`; crypto_alt avg `0.3512` n `240`; crypto_major avg `0.3831` n `8`; equity avg `0.0678` n `198`; fx avg `-0.0022` n `6`; index avg `0.0023` n `27`; metal avg `-0.0031` n `21`; unknown avg `3.2332` n `1208`
- 4h: commodity avg `-0.1397` n `13`; crypto_alt avg `-1.2945` n `240`; crypto_major avg `-2.0247` n `8`; equity avg `-0.7078` n `198`; fx avg `-0.0077` n `6`; index avg `-0.0741` n `27`; metal avg `-0.0017` n `21`; unknown avg `5.33` n `1192`
- 24h: commodity avg `-0.5838` n `13`; crypto_alt avg `1.3951` n `240`; crypto_major avg `1.5364` n `8`; equity avg `0.2705` n `197`; fx avg `0.0554` n `6`; index avg `-0.0383` n `27`; metal avg `0.2622` n `21`; unknown avg `26.5208` n `1105`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1374`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1319`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1103`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0717`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0704`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
