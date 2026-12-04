# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T22:52:34.267953+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-7.7109` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `7.6308` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-7.4819` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-6.0365` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_commodity_crypto_divergence: score `-5.6921` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `5.691` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-5.6581` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `-4.9945` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0569` n `13`; crypto_alt avg `-6.3095` n `240`; crypto_major avg `-5.5592` n `8`; equity avg `-0.5347` n `169`; fx avg `-0.0149` n `6`; index avg `-0.0464` n `27`; metal avg `-0.1293` n `21`; unknown avg `4.3725` n `1268`
- 1h: commodity avg `-0.0616` n `13`; crypto_alt avg `-6.7122` n `240`; crypto_major avg `-5.7537` n `8`; equity avg `-0.7592` n `169`; fx avg `-0.0077` n `6`; index avg `-0.0627` n `27`; metal avg `-0.0956` n `21`; unknown avg `166.5664` n `1238`
- 4h: commodity avg `-0.2553` n `13`; crypto_alt avg `-8.2167` n `240`; crypto_major avg `-7.7372` n `8`; equity avg `-1.7007` n `169`; fx avg `-0.0195` n `6`; index avg `-0.1064` n `27`; metal avg `-0.0263` n `21`; unknown avg `0.2798` n `1141`
- 24h: commodity avg `-0.9311` n `13`; crypto_alt avg `-13.0925` n `240`; crypto_major avg `-13.4419` n `8`; equity avg `-5.2207` n `169`; fx avg `0.0034` n `6`; index avg `-0.5752` n `27`; metal avg `0.1692` n `21`; unknown avg `33.1161` n `1015`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1234`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
