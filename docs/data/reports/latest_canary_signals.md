# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T15:52:25.415696+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.7132` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.3335` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.2121` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-2.1378` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0357` n `13`; crypto_alt avg `0.2464` n `240`; crypto_major avg `0.0252` n `8`; equity avg `0.0409` n `169`; fx avg `-0.0122` n `6`; index avg `-0.0081` n `27`; metal avg `0.0097` n `21`; unknown avg `-0.3132` n `1281`
- 1h: commodity avg `0.0923` n `13`; crypto_alt avg `-0.427` n `240`; crypto_major avg `-0.6925` n `8`; equity avg `-0.1456` n `169`; fx avg `-0.0046` n `6`; index avg `0.0072` n `27`; metal avg `-0.1415` n `21`; unknown avg `-0.3144` n `1267`
- 4h: commodity avg `0.3552` n `13`; crypto_alt avg `-0.9491` n `240`; crypto_major avg `-2.358` n `8`; equity avg `-0.1459` n `169`; fx avg `0.0053` n `6`; index avg `-0.0245` n `27`; metal avg `-0.2202` n `21`; unknown avg `-0.4014` n `1252`
- 24h: commodity avg `0.5699` n `13`; crypto_alt avg `-1.1417` n `240`; crypto_major avg `-2.9949` n `8`; equity avg `0.3907` n `169`; fx avg `0.0086` n `6`; index avg `-0.0292` n `27`; metal avg `-0.6477` n `21`; unknown avg `0.8858` n `1148`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1484`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0658`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0648`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0616`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0602`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0546`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0523`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0485`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0485`, n `668`, weak_sample_signal
