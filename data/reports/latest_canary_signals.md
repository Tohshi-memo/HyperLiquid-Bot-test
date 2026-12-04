# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T23:22:34.462615+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-8.0932` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `8.0788` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-8.0147` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-6.0735` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_commodity_crypto_divergence: score `-6.0498` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `5.961` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-5.836` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `-5.0178` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0366` n `13`; crypto_alt avg `2.5204` n `240`; crypto_major avg `3.1817` n `8`; equity avg `0.2507` n `169`; fx avg `-0.0257` n `6`; index avg `0.0221` n `27`; metal avg `-0.0226` n `21`; unknown avg `1.9587` n `1268`
- 1h: commodity avg `-0.0456` n `13`; crypto_alt avg `-7.6749` n `240`; crypto_major avg `-6.0954` n `8`; equity avg `-1.0776` n `169`; fx avg `-0.0444` n `6`; index avg `-0.1344` n `27`; metal avg `-0.2594` n `21`; unknown avg `4.6781` n `1240`
- 4h: commodity avg `-0.1866` n `13`; crypto_alt avg `-9.4781` n `240`; crypto_major avg `-8.2798` n `8`; equity avg `-2.2063` n `169`; fx avg `-0.0517` n `6`; index avg `-0.201` n `27`; metal avg `-0.2651` n `21`; unknown avg `0.9377` n `1141`
- 24h: commodity avg `-0.9408` n `13`; crypto_alt avg `-13.4464` n `240`; crypto_major avg `-13.1133` n `8`; equity avg `-5.3095` n `169`; fx avg `-0.0471` n `6`; index avg `-0.6212` n `27`; metal avg `0.1205` n `21`; unknown avg `12.311` n `1011`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1277`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
