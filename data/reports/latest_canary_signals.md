# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T10:52:29.067475+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.7456` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.6768` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0166` n `13`; crypto_alt avg `-0.0809` n `239`; crypto_major avg `-0.0186` n `8`; equity avg `0.0567` n `168`; fx avg `0.0089` n `6`; index avg `0.0101` n `27`; metal avg `-0.0136` n `20`; unknown avg `7.0268` n `1264`
- 1h: commodity avg `0.0166` n `13`; crypto_alt avg `-0.5026` n `239`; crypto_major avg `-0.3675` n `8`; equity avg `-0.0215` n `168`; fx avg `-0.0017` n `6`; index avg `0.0056` n `27`; metal avg `-0.0439` n `20`; unknown avg `96.4434` n `1204`
- 4h: commodity avg `-0.0273` n `13`; crypto_alt avg `-1.5409` n `239`; crypto_major avg `-1.8133` n `8`; equity avg `-0.719` n `168`; fx avg `0.0166` n `6`; index avg `-0.0677` n `27`; metal avg `-0.1365` n `20`; unknown avg `106.303` n `1156`
- 24h: commodity avg `0.0722` n `13`; crypto_alt avg `-3.1861` n `239`; crypto_major avg `-1.6476` n `8`; equity avg `0.0923` n `168`; fx avg `0.0124` n `6`; index avg `0.0385` n `27`; metal avg `-0.1101` n `20`; unknown avg `51.9828` n `1075`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1429`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.065`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0594`, n `668`, weak_sample_signal
