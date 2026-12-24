# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T18:37:34.660699+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `-1.6022` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.5197` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0021` n `13`; crypto_alt avg `-0.3083` n `240`; crypto_major avg `-0.4347` n `8`; equity avg `0.0113` n `198`; fx avg `0.0021` n `6`; index avg `0.004` n `27`; metal avg `0.0149` n `21`; unknown avg `0.7287` n `1368`
- 1h: commodity avg `-0.1469` n `13`; crypto_alt avg `-1.0654` n `240`; crypto_major avg `-1.5769` n `8`; equity avg `-0.6007` n `198`; fx avg `0.0101` n `6`; index avg `-0.0572` n `27`; metal avg `0.0253` n `21`; unknown avg `10.679` n `1350`
- 4h: commodity avg `-0.036` n `13`; crypto_alt avg `-0.3607` n `240`; crypto_major avg `-0.3109` n `8`; equity avg `-0.2912` n `198`; fx avg `0.0192` n `6`; index avg `-0.045` n `27`; metal avg `0.0194` n `21`; unknown avg `2.7458` n `1334`
- 24h: commodity avg `-0.5093` n `13`; crypto_alt avg `1.6781` n `240`; crypto_major avg `1.6378` n `8`; equity avg `0.9791` n `197`; fx avg `0.085` n `6`; index avg `0.0512` n `27`; metal avg `0.432` n `21`; unknown avg `24.9031` n `1075`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1396`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1342`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.103`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0669`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
