# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T20:22:35.220477+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.2841` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.2375` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.2133` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.6004` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0216` n `13`; crypto_alt avg `0.0522` n `240`; crypto_major avg `0.0946` n `8`; equity avg `0.0286` n `198`; fx avg `0.006` n `6`; index avg `-0.0016` n `27`; metal avg `-0.012` n `21`; unknown avg `0.8179` n `1368`
- 1h: commodity avg `-0.0459` n `13`; crypto_alt avg `-0.2245` n `240`; crypto_major avg `-0.2383` n `8`; equity avg `-0.0353` n `198`; fx avg `-0.0037` n `6`; index avg `-0.0079` n `27`; metal avg `-0.0178` n `21`; unknown avg `0.0901` n `1334`
- 4h: commodity avg `-0.1034` n `13`; crypto_alt avg `-1.7037` n `240`; crypto_major avg `-2.3167` n `8`; equity avg `-0.7163` n `198`; fx avg `-0.0144` n `6`; index avg `-0.0792` n `27`; metal avg `-0.0326` n `21`; unknown avg `3.7072` n `1330`
- 24h: commodity avg `-0.6282` n `13`; crypto_alt avg `1.1194` n `240`; crypto_major avg `1.1507` n `8`; equity avg `0.5562` n `197`; fx avg `0.0577` n `6`; index avg `0.0014` n `27`; metal avg `0.3247` n `21`; unknown avg `23.3176` n `1073`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1378`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1335`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.072`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0641`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.062`, n `668`, weak_sample_signal
