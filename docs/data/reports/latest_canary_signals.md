# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T20:37:37.081860+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.1222` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.0634` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.0555` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-1.5215` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0123` n `13`; crypto_alt avg `-0.0245` n `240`; crypto_major avg `-0.0056` n `8`; equity avg `0.0139` n `198`; fx avg `-0.0092` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0041` n `21`; unknown avg `3.8798` n `1366`
- 1h: commodity avg `-0.0226` n `13`; crypto_alt avg `-0.1996` n `240`; crypto_major avg `-0.1396` n `8`; equity avg `-0.0069` n `198`; fx avg `-0.0028` n `6`; index avg `-0.0075` n `27`; metal avg `-0.0214` n `21`; unknown avg `3.6942` n `1336`
- 4h: commodity avg `-0.0802` n `13`; crypto_alt avg `-1.7438` n `240`; crypto_major avg `-2.1357` n `8`; equity avg `-0.6142` n `198`; fx avg `-0.0084` n `6`; index avg `-0.0723` n `27`; metal avg `-0.0135` n `21`; unknown avg `9.0232` n `1334`
- 24h: commodity avg `-0.6447` n `13`; crypto_alt avg `1.0521` n `240`; crypto_major avg `1.0093` n `8`; equity avg `0.5286` n `197`; fx avg `0.0401` n `6`; index avg `-0.0057` n `27`; metal avg `0.2862` n `21`; unknown avg `22.9235` n `1075`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1383`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1331`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0722`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0715`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal
