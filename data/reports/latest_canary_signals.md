# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T17:52:25.446237+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `3.9552` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `3.9044` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `3.3837` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `3.383` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `2.9262` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_equity_divergence: score `2.5197` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.46` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0006` n `13`; crypto_alt avg `0.3303` n `240`; crypto_major avg `0.6571` n `8`; equity avg `0.1586` n `169`; fx avg `0.0` n `6`; index avg `0.0138` n `27`; metal avg `0.0072` n `21`; unknown avg `2.5421` n `1247`
- 1h: commodity avg `0.0204` n `13`; crypto_alt avg `2.7816` n `240`; crypto_major avg `3.4041` n `8`; equity avg `0.8844` n `169`; fx avg `-0.0031` n `6`; index avg `0.0826` n `27`; metal avg `0.0211` n `21`; unknown avg `10.5283` n `1227`
- 4h: commodity avg `0.0226` n `13`; crypto_alt avg `3.2434` n `240`; crypto_major avg `3.9778` n `8`; equity avg `1.0516` n `169`; fx avg `0.0265` n `6`; index avg `0.0959` n `27`; metal avg `0.0734` n `21`; unknown avg `5.7816` n `1213`
- 24h: commodity avg `-0.1312` n `13`; crypto_alt avg `-8.7838` n `240`; crypto_major avg `-9.1056` n `8`; equity avg `-1.3513` n `169`; fx avg `-0.0107` n `6`; index avg `-0.1103` n `27`; metal avg `-0.0241` n `21`; unknown avg `190.6098` n `1051`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0672`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.057`, n `668`, weak_sample_signal
